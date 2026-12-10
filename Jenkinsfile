pipeline {

    agent any

    triggers {
        githubPush()
    }

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    environment {

        OCP_API = 'https://api.mc3.vpslab.com:6443'

        APP_NAMESPACE = 'httpd-web'

        BUILD_CONFIG = 'httpd-webapp'

        GITOPS_REPO = 'https://github.com/Vageesh7795/argocd-openshift-demo.git'

    }

    stages {

        stage('Checkout Application') {

            steps {

                checkout scm

                echo 'Application source checked out successfully'

            }
        }

        stage('Build and Push Image') {

            steps {

                withCredentials([
                    string(
                        credentialsId: 'ocp-ci-token',
                        variable: 'OCP_TOKEN'
                    )
                ]) {

                    sh '''
                        set -eu

                        export KUBECONFIG="$(mktemp)"

                        trap 'rm -f "$KUBECONFIG"' EXIT

                        echo "Connecting to OpenShift"

                        oc login \
                          --token="$OCP_TOKEN" \
                          --server="$OCP_API"

                        echo "Starting OpenShift Binary Build"

                        oc start-build "$BUILD_CONFIG" \
                          --from-dir="$WORKSPACE" \
                          --follow \
                          -n "$APP_NAMESPACE"

                        echo "Getting image digest"

                        IMAGE=$(oc get istag \
                          "$BUILD_CONFIG:latest" \
                          -n "$APP_NAMESPACE" \
                          -o jsonpath='{.image.dockerImageReference}')

                        if [ -z "$IMAGE" ]; then
                            echo "ERROR: Image not found"
                            exit 1
                        fi

                        case "$IMAGE" in
                            *@sha256:*) ;;
                            *)
                                echo "ERROR: Image is not digest-pinned"
                                exit 1
                                ;;
                        esac

                        echo "$IMAGE" > "$WORKSPACE/image.txt"

                        echo "Image build successful: $IMAGE"
                    '''
                }
            }
        }

        stage('Update GitOps Repository') {

            steps {

                script {

                    env.BUILT_IMAGE = readFile('image.txt').trim()

                }

                dir('gitops') {

                    git branch: 'main',
                        credentialsId: 'gitops-write',
                        url: "${GITOPS_REPO}"

                    sh '''
                        set -eu

                        echo "Updating Kubernetes deployment image"

                        sed -i -E \
                          "s|^([[:space:]]*image:).*|\\1 ${BUILT_IMAGE}|" \
                          app/deployment.yaml

                        git config user.name "Jenkins CI"

                        git config user.email "jenkins-ci@example.com"

                        git add app/deployment.yaml

                        if ! git diff --cached --quiet; then

                            git commit -m "Update HTTPD image to ${BUILD_NUMBER}"

                        else

                            echo "No changes to commit"

                        fi
                    '''

                    withCredentials([
                        usernamePassword(
                            credentialsId: 'gitops-write',
                            usernameVariable: 'GIT_USER',
                            passwordVariable: 'GIT_TOKEN'
                        )
                    ]) {

                        sh '''
                            set -eu

                            AUTH=$(printf '%s' \
                              "$GIT_USER:$GIT_TOKEN" | base64 | tr -d '\\n')

                            git -c http.extraheader="AUTHORIZATION: basic $AUTH" \
                              push origin HEAD:main
                        '''
                    }
                }
            }
        }
    }

    post {

        success {

            echo 'SUCCESS: Image built and pushed.'

            echo 'SUCCESS: GitOps manifest updated.'

        }

        failure {

            echo 'FAILED: Check Jenkins Console Output.'

        }

    }
}
