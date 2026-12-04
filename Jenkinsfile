pipeline {
  agent any

  options {
    disableConcurrentBuilds()
    timestamps()
  }

  parameters {
    choice(
      name: 'DEPLOY_ENV',
      choices: ['test-ed', 'qauatdemolab', 'demolab', 'bcsystems', 'wbservices'],
      description: 'Select the GKE environment to deploy to.'
    )
    booleanParam(name: 'ENABLE_LOGICMONITOR', defaultValue: true, description: 'Add LogicMonitor logs, metrics, and traces exporters for this deployment.')
    booleanParam(name: 'DRY_RUN', defaultValue: false, description: 'Render and validate the Helm release without applying changes to the cluster.')
  }

  stages {
    stage('Resolve environment') {
      steps {
        dir('.') {
          script {
            def targetConfig = [:]
            readFile('deploy/environments.properties').readLines().each { rawLine ->
              def line = rawLine.trim()
              if (line && !line.startsWith('#')) {
                def separator = line.indexOf('=')
                if (separator > 0) {
                  targetConfig[line.substring(0, separator).trim()] = line.substring(separator + 1).trim()
                }
              }
            }

            def prefix = "${params.DEPLOY_ENV}."
            def requiredFields = [
              projectId: targetConfig["${prefix}projectId"],
              clusterName: targetConfig["${prefix}clusterName"],
              location: targetConfig["${prefix}location"],
              clusterLocationType: targetConfig["${prefix}clusterLocationType"],
              namespace: targetConfig["${prefix}namespace"]
            ]
            def missingFields = requiredFields.findAll { key, value -> !value }.keySet()
            if (missingFields) {
              error("Environment '${params.DEPLOY_ENV}' is missing: ${missingFields.join(', ')} in deploy/environments.properties")
            }
            if (!(requiredFields.clusterLocationType in ['zone', 'region'])) {
              error("Environment '${params.DEPLOY_ENV}' clusterLocationType must be 'zone' or 'region' in deploy/environments.properties")
            }

            def valuesFile = targetConfig["${prefix}helmValuesFile"]
            if (valuesFile && !fileExists(valuesFile)) {
              error("Helm values file does not exist: ${valuesFile}")
            }
            def ingressManifest = targetConfig["${prefix}ingressManifest"] ?: ""
            def ingressName = targetConfig["${prefix}ingressName"] ?: ""
            if (ingressManifest && !fileExists(ingressManifest)) {
              error("Ingress manifest does not exist: ${ingressManifest}")
            }

            def imageRepository = targetConfig["${prefix}imageRepository"]
            def cloudBuildRegion = targetConfig["${prefix}cloudBuildRegion"]
            def missingBuildFields = [imageRepository: imageRepository, cloudBuildRegion: cloudBuildRegion]
              .findAll { key, value -> !value }
              .keySet()
            if (missingBuildFields) {
              error("Environment '${params.DEPLOY_ENV}' is missing image build settings: ${missingBuildFields.join(', ')} in deploy/environments.properties")
            }
            if (!(imageRepository ==~ /[a-z0-9-]+-docker\.pkg\.dev\/[a-z0-9][a-z0-9.-]*\/[a-z0-9][a-z0-9._-]*\/[a-z0-9][a-z0-9._-]*/)) {
              error("${prefix}imageRepository must be a full Artifact Registry image path")
            }
            if (!(cloudBuildRegion ==~ /[a-z0-9-]+/)) {
              error("${prefix}cloudBuildRegion must be a Cloud Build region")
            }

            env.DEPLOY_IMAGE_TAG = sh(script: 'git rev-parse --short=12 HEAD', returnStdout: true).trim()
            env.CLOUDSDK_CONFIG = "${env.WORKSPACE}/.gcloud"
            env.DEPLOY_IMAGE_REPOSITORY = imageRepository
            env.DEPLOY_CLOUD_BUILD_REGION = cloudBuildRegion

            def helmValuesFiles = []
            if (valuesFile) {
              helmValuesFiles << valuesFile
            }
            def lmPortalName = null
            if (params.ENABLE_LOGICMONITOR) {
              lmPortalName = targetConfig["${prefix}logicmonitorPortalName"] ?: targetConfig["${prefix}portalName"]
              if (!lmPortalName) {
                error("LogicMonitor is enabled, but environment '${params.DEPLOY_ENV}' is missing its portal name in deploy/environments.properties")
              }
              if (!(lmPortalName ==~ /[a-z0-9]([-a-z0-9]*[a-z0-9])?/)) {
                error("${prefix}logicmonitorPortalName must be a portal name only, such as wbservices")
              }
              env.DEPLOY_LOGICMONITOR_PORTAL_NAME = lmPortalName
              helmValuesFiles << 'deploy/helm/astronomyshop/values-logicmonitor.yaml'
              helmValuesFiles << 'deploy/helm/jenkins-logicmonitor-generated.yaml'
            }

            def indentBlock = { String source, String indentation ->
              source.readLines().collect { indentation + it }.join('\n')
            }
            def postgresSql = indentBlock(readFile('src/postgresql/init.sql'), '              ')
            def flagdJson = indentBlock(readFile('src/flagd/demo.flagd.json'), '              ')
            def generatedValues = """astronomyshop:
  image:
    repository: "${imageRepository}"
    tag: "${env.DEPLOY_IMAGE_TAG}"
demo:
  components:
    frontend:
      imageOverride:
        repository: "${imageRepository}"
        tag: "${env.DEPLOY_IMAGE_TAG}"
    astronomy-db:
      mountedConfigMaps:
        - name: postgresql-init
          mountPath: /docker-entrypoint-initdb.d
          data:
            init.sql: |
${postgresSql}
    flagd:
      additionalVolumes: []
      mountedConfigMaps:
        - name: config-ro
          mountPath: /config-ro
          data:
            demo.flagd.json: |
${flagdJson}
"""
            env.DEPLOY_LOGICMONITOR_VALUES_FILE = 'deploy/helm/jenkins-generated.yaml'
            writeFile file: env.DEPLOY_LOGICMONITOR_VALUES_FILE, text: generatedValues
            helmValuesFiles << env.DEPLOY_LOGICMONITOR_VALUES_FILE

            env.DEPLOY_LOGICMONITOR_ENABLED = params.ENABLE_LOGICMONITOR.toString()
            env.DEPLOY_LOGICMONITOR_PORTAL_NAME = params.ENABLE_LOGICMONITOR ? env.DEPLOY_LOGICMONITOR_PORTAL_NAME : ''
            env.DEPLOY_PROJECT_ID = requiredFields.projectId
            env.DEPLOY_CLUSTER_NAME = requiredFields.clusterName
            env.DEPLOY_LOCATION = requiredFields.location
            env.DEPLOY_CLUSTER_LOCATION_TYPE = requiredFields.clusterLocationType
            env.DEPLOY_NAMESPACE = requiredFields.namespace
            env.DEPLOY_INGRESS_NAME = ingressName
            env.DEPLOY_INGRESS_MANIFEST = ingressManifest
            env.DEPLOY_HELM_VALUES = helmValuesFiles.join(' ')
          }
        }
      }
    }

    stage('Check deployment prerequisites') {
      steps {
        dir('.') {
          withCredentials([file(credentialsId: 'gcp-jenkins-sa', variable: 'GCP_SERVICE_ACCOUNT_KEY')]) {
            sh '''#!/usr/bin/env bash
            set -euo pipefail

            command -v gcloud >/dev/null || { echo "gcloud is required on this Jenkins agent" >&2; exit 1; }
            command -v kubectl >/dev/null || { echo "kubectl is required on this Jenkins agent" >&2; exit 1; }

            export CLOUDSDK_CONFIG="$WORKSPACE/.gcloud"
            mkdir -p "$CLOUDSDK_CONFIG"
            gcloud auth activate-service-account \
              --key-file="$GCP_SERVICE_ACCOUNT_KEY" \
              --project="$DEPLOY_PROJECT_ID" \
              --quiet
            gcloud config set project "$DEPLOY_PROJECT_ID" --quiet

            case "$DEPLOY_CLUSTER_LOCATION_TYPE" in
              zone)
                gcloud container clusters get-credentials "$DEPLOY_CLUSTER_NAME" \
                  --zone "$DEPLOY_LOCATION" \
                  --project "$DEPLOY_PROJECT_ID"
                ;;
              region)
                gcloud container clusters get-credentials "$DEPLOY_CLUSTER_NAME" \
                  --region "$DEPLOY_LOCATION" \
                  --project "$DEPLOY_PROJECT_ID"
                ;;
              *)
                echo "Unsupported cluster location type: $DEPLOY_CLUSTER_LOCATION_TYPE" >&2
                exit 1
                ;;
            esac

            if [[ -n "$DEPLOY_INGRESS_NAME" ]]; then
              existing_ingress="$(kubectl get ingress "$DEPLOY_INGRESS_NAME" --namespace "$DEPLOY_NAMESPACE" --ignore-not-found -o name)"
            else
              ingress_backends="$(kubectl get ingress --namespace "$DEPLOY_NAMESPACE" -o jsonpath='{range .items[*]}{range .spec.rules[*].http.paths[*]}{.backend.service.name}{"\n"}{end}{end}')"
              if printf '%s\n' "$ingress_backends" | grep -Fqx 'frontend-proxy'; then
                existing_ingress="frontend-proxy-ingress"
              else
                existing_ingress=""
              fi
            fi
            if [[ -n "$existing_ingress" ]]; then
              echo "An application Ingress already exists in namespace '$DEPLOY_NAMESPACE'; preserving it without changes."
            elif [[ -n "$DEPLOY_INGRESS_MANIFEST" ]]; then
              kubectl create --dry-run=client --namespace "$DEPLOY_NAMESPACE" -f "$DEPLOY_INGRESS_MANIFEST" >/dev/null
              echo "No frontend-proxy Ingress exists; configured manifest is ready to create after the Helm deployment."
            else
              echo "No Ingress routes to frontend-proxy in namespace '$DEPLOY_NAMESPACE', and no ingressManifest is configured for '$DEPLOY_ENV'." >&2
              exit 1
            fi
            '''
          }
          script {
            if (env.DEPLOY_LOGICMONITOR_ENABLED == 'true') {
              def secretInventory = sh(
                script: '''#!/usr/bin/env bash
                  set -euo pipefail
                  kubectl get secrets --namespace "$DEPLOY_NAMESPACE" \
                    -o go-template='{{range .items}}{{.metadata.name}}={{range $key, $value := .data}}{{$key}},{{end}};{{end}}'
                ''',
                returnStdout: true
              ).trim()

              def roleAliases = [
                accessId: ['accessid', 'logicmonitoraccessid', 'lmaccessid', 'apiaccessid'],
                accessKey: ['accesskey', 'logicmonitoraccesskey', 'lmaccesskey', 'apiaccesskey'],
                bearerToken: ['bearertoken', 'logicmonitorbearertoken', 'lmbearertoken', 'apitoken', 'logicmonitorapitoken']
              ]
              def candidates = secretInventory.split(';').findAll { it }.collect { entry ->
                def parts = entry.split('=', 2)
                def secretKeys = parts.size() > 1 ? parts[1].split(',').findAll { it } : []
                def matchedKeys = [:]
                roleAliases.each { role, aliases ->
                  matchedKeys[role] = secretKeys.find { keyName ->
                    def normalized = keyName.toLowerCase().replaceAll(/[^a-z0-9]/, '')
                    aliases.contains(normalized)
                  }
                }
                [name: parts[0], keys: matchedKeys]
              }.findAll { candidate ->
                roleAliases.keySet().every { role -> candidate.keys[role] }
              }

              if (candidates.size() != 1) {
                def inventorySummary = secretInventory.split(';').findAll { it }.collect { entry ->
                  def parts = entry.split('=', 2)
                  "${parts[0]}: ${parts.size() > 1 ? parts[1].replaceAll(/,$/, '') : '(no data keys)'}"
                }.join('; ')
                def detail = candidates.isEmpty()
                  ? 'No Secret contains recognizable access ID, access key, and bearer/API token keys.'
                  : "Multiple Secrets match: ${candidates.collect { it.name }.join(', ')}. Keep one matching credential Secret in this namespace."
                error("${detail} Namespace '${env.DEPLOY_NAMESPACE}'. Secret names and key names found: ${inventorySummary ?: '(none)'}")
              }

              def discovered = candidates[0]
              env.DEPLOY_LOGICMONITOR_SECRET_NAME = discovered.name
              env.DEPLOY_LOGICMONITOR_ACCESS_ID_KEY = discovered.keys.accessId
              env.DEPLOY_LOGICMONITOR_ACCESS_KEY_KEY = discovered.keys.accessKey
              env.DEPLOY_LOGICMONITOR_BEARER_TOKEN_KEY = discovered.keys.bearerToken

              def logicMonitorValues = """demo:
  opentelemetry-collector:
    extraEnvs:
      - name: LOGICMONITOR_PORTAL_NAME
        value: \"${env.DEPLOY_LOGICMONITOR_PORTAL_NAME}\"
      - name: LOGICMONITOR_ACCESS_ID
        valueFrom:
          secretKeyRef:
            name: \"${discovered.name}\"
            key: \"${discovered.keys.accessId}\"
      - name: LOGICMONITOR_ACCESS_KEY
        valueFrom:
          secretKeyRef:
            name: \"${discovered.name}\"
            key: \"${discovered.keys.accessKey}\"
      - name: LOGICMONITOR_BEARER_TOKEN
        valueFrom:
          secretKeyRef:
            name: \"${discovered.name}\"
            key: \"${discovered.keys.bearerToken}\"
"""
              writeFile file: 'deploy/helm/jenkins-logicmonitor-generated.yaml', text: logicMonitorValues
              echo "Discovered LogicMonitor Secret '${discovered.name}' and matched its credential key names in namespace '${env.DEPLOY_NAMESPACE}'."
            }
          }
        }
      }
    }

    stage('Confirm deployment') {
      when {
        not { expression { params.DRY_RUN } }
      }
      steps {
        timeout(time: 30, unit: 'MINUTES') {
          input(
            message: "Deploy to ${params.DEPLOY_ENV}? Project: ${env.DEPLOY_PROJECT_ID}; cluster: ${env.DEPLOY_CLUSTER_NAME}; cluster location: ${env.DEPLOY_CLUSTER_LOCATION_TYPE} ${env.DEPLOY_LOCATION}; Cloud Build region: ${env.DEPLOY_CLOUD_BUILD_REGION}; namespace: ${env.DEPLOY_NAMESPACE}; LogicMonitor: ${params.ENABLE_LOGICMONITOR ? 'enabled' : 'disabled'}",
            ok: 'Deploy'
          )
        }
      }
    }

    stage('Build and publish custom images') {
      when {
        not { expression { params.DRY_RUN } }
      }
      steps {
        dir('.') {
          withCredentials([file(credentialsId: 'gcp-jenkins-sa', variable: 'GCP_SERVICE_ACCOUNT_KEY')]) {
            sh '''#!/usr/bin/env bash
            set -euo pipefail

            command -v gcloud >/dev/null || { echo "gcloud is required on this Jenkins agent" >&2; exit 1; }
            export CLOUDSDK_CONFIG="$WORKSPACE/.gcloud"
            gcloud auth activate-service-account \
              --key-file="$GCP_SERVICE_ACCOUNT_KEY" \
              --project="$DEPLOY_PROJECT_ID" \
              --quiet
            gcloud builds submit \
              --project "$DEPLOY_PROJECT_ID" \
              --region "$DEPLOY_CLOUD_BUILD_REGION" \
              --config deploy/cloudbuild/custom-images.yaml \
              --substitutions="_IMAGE_REPOSITORY=$DEPLOY_IMAGE_REPOSITORY,_IMAGE_TAG=$DEPLOY_IMAGE_TAG" \
              .
            '''
          }
        }
      }
    }

    stage('Apply or dry-run selected environment') {
      steps {
        dir('.') {
          sh("""#!/usr/bin/env bash
            set -euo pipefail

            command -v helm >/dev/null || { echo 'helm is required on this Jenkins agent' >&2; exit 1; }

            if [[ "\$DRY_RUN" == "true" ]]; then
              make dry-run-kubernetes \\
                OTEL_DEMO_NAMESPACE="\$DEPLOY_NAMESPACE" \\
                OTEL_DEMO_HELM_VALUES="\$DEPLOY_HELM_VALUES"
            else
              make deploy-kubernetes \\
                OTEL_DEMO_NAMESPACE="\$DEPLOY_NAMESPACE" \\
                OTEL_DEMO_HELM_VALUES="\$DEPLOY_HELM_VALUES"
            fi
          """)
        }
      }
    }

    stage('Create ingress only if missing') {
      when {
        not { expression { params.DRY_RUN } }
      }
      steps {
        dir('.') {
          sh '''#!/usr/bin/env bash
            set -euo pipefail

            if [[ -n "$DEPLOY_INGRESS_NAME" ]]; then
              existing_ingress="$(kubectl get ingress "$DEPLOY_INGRESS_NAME" --namespace "$DEPLOY_NAMESPACE" --ignore-not-found -o name)"
            else
              ingress_backends="$(kubectl get ingress --namespace "$DEPLOY_NAMESPACE" -o jsonpath='{range .items[*]}{range .spec.rules[*].http.paths[*]}{.backend.service.name}{"\n"}{end}{end}')"
              if printf '%s\n' "$ingress_backends" | grep -Fqx 'frontend-proxy'; then
                existing_ingress="frontend-proxy-ingress"
              else
                existing_ingress=""
              fi
            fi
            if [[ -n "$existing_ingress" ]]; then
              echo "An application Ingress already exists; leaving its host, IP, annotations, and rules untouched."
              exit 0
            fi

            if [[ -z "$DEPLOY_INGRESS_MANIFEST" ]]; then
              echo "No ingressManifest is configured for '$DEPLOY_ENV'; refusing to create an Ingress with guessed host or IP settings." >&2
              exit 1
            fi

            kubectl create --namespace "$DEPLOY_NAMESPACE" -f "$DEPLOY_INGRESS_MANIFEST"
          '''
        }
      }
    }
  }

  post {
    always {
      dir('.') {
        sh 'rm -f deploy/helm/jenkins-generated.yaml deploy/helm/jenkins-logicmonitor-generated.yaml'
        sh 'rm -rf "$WORKSPACE/.gcloud"'
      }
    }
  }
}
