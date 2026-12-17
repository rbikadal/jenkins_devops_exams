pipeline {

    // ----------------------------------------------------------------------
    // Variables globales
    // ----------------------------------------------------------------------
        
    agent any   // le build tourne sur le contrôleur Jenkins (la VM)

    options {
        disableConcurrentBuilds()   // un seul build à la fois par branche
    }

    environment {
        DOCKER_ID    = "rbikadal"            // compte DockerHub
        MOVIE_IMAGE  = "movie-service"       // 2 images au lieu d'une seule dans le cours
        CAST_IMAGE   = "cast-service"
        DOCKER_TAG   = "v.${BUILD_ID}.0"     // tag unique par build, comme le cours
        COMPOSE_PROJECT = "acceptance"       // nom fixe du projet docker compose de test
    }


    stages {

        // ------------------------------------------------------------------
        // 1. Construire les 2 images
        // ------------------------------------------------------------------
        stage('Docker Build') {
            steps {
                script {
                    sh '''
                    docker build -t $DOCKER_ID/$MOVIE_IMAGE:$DOCKER_TAG ./movie-service
                    docker build -t $DOCKER_ID/$CAST_IMAGE:$DOCKER_TAG ./cast-service
                    '''
                }
            }
        }

        // ------------------------------------------------------------------
        // 2. Lancer l'application complète avec le docker-compose fourni
        // ------------------------------------------------------------------
        stage('Docker run') {
            steps {
                script {
                    sh '''
                    # Nettoie un éventuel reste d'un build précédent
                    docker compose -p $COMPOSE_PROJECT down -v --remove-orphans

                    # D'abord les bases, puis on attend qu'elles acceptent les connexions TCP
                    docker compose -p $COMPOSE_PROJECT up -d movie_db cast_db
                    for i in $(seq 1 30); do
                        docker compose -p $COMPOSE_PROJECT exec -T movie_db pg_isready -h 127.0.0.1 -U movie_db_username && \
                        docker compose -p $COMPOSE_PROJECT exec -T cast_db pg_isready -h 127.0.0.1 -U cast_db_username && break
                        sleep 2
                    done

                    # Puis les services et nginx
                    docker compose -p $COMPOSE_PROJECT up -d --build

                    # On attend que nginx réponde pour les 2 services
                    for i in $(seq 1 30); do
                        curl -sf -o /dev/null http://localhost:8080/api/v1/movies/docs && \
                        curl -sf -o /dev/null http://localhost:8080/api/v1/casts/docs && break
                        sleep 2
                    done
                    '''
                }
            }
        }

        // ------------------------------------------------------------------
        // 3. Tests d'acceptation à travers nginx
        // ------------------------------------------------------------------
        stage('Test Acceptance') {
            steps {
                script {
                    sh '''
                    # Les 2 services répondent (curl -f échoue si code HTTP >= 400)
                    curl -sf -o /dev/null http://localhost:8080/api/v1/movies/docs
                    curl -sf -o /dev/null http://localhost:8080/api/v1/casts/docs

                    # Création d'un acteur : 201 attendu
                    test "$(curl -s -o /dev/null -w '%{http_code}' -X POST http://localhost:8080/api/v1/casts/ \
                        -H 'Content-Type: application/json' \
                        -d '{"name": "Leonardo DiCaprio", "nationality": "USA"}')" = "201"

                    # Création d'un film avec cet acteur : 201 attendu (movie appelle cast)
                    test "$(curl -s -o /dev/null -w '%{http_code}' -X POST http://localhost:8080/api/v1/movies/ \
                        -H 'Content-Type: application/json' \
                        -d '{"name": "Inception", "plot": "Test", "genres": ["SF"], "casts_id": [1]}')" = "201"

                    # Contre-épreuve : acteur inexistant, 404 attendu
                    test "$(curl -s -o /dev/null -w '%{http_code}' -X POST http://localhost:8080/api/v1/movies/ \
                        -H 'Content-Type: application/json' \
                        -d '{"name": "Test", "plot": "Test", "genres": ["SF"], "casts_id": [999]}')" = "404"
                    '''
                }
            }
            post {
                always {
                    // On arrête et on supprime l'environnement de test, succès ou échec
                    sh 'docker compose -p $COMPOSE_PROJECT down -v --remove-orphans'
                }
            }
        }

        // ------------------------------------------------------------------
        // 4. Pousser les 2 images sur DockerHub
        // ------------------------------------------------------------------
        stage('Docker Push') {
            environment {
                DOCKER_PASS = credentials("DOCKER_HUB_PASS")   // credential "Secret text"
            }
            steps {
                script {
                    sh '''
                    echo $DOCKER_PASS | docker login -u $DOCKER_ID --password-stdin
                    docker push $DOCKER_ID/$MOVIE_IMAGE:$DOCKER_TAG
                    docker push $DOCKER_ID/$CAST_IMAGE:$DOCKER_TAG
                    '''
                }
            }
        }

        // ------------------------------------------------------------------
        // 5. Déploiements
        //    Ordre : bases -> cast-service -> movie-service -> nginx
        // ------------------------------------------------------------------
        stage('Deploiement en dev') {
            environment {
                KUBECONFIG = credentials("config")   // credential "Secret file"
            }
            steps {
                script {
                    sh '''
                    for f in k8s/*-db-*.yaml; do kubectl apply -n dev -f $f; done
                    helm upgrade --install cast-service charts/ -f charts/values-cast.yaml --set image.tag=$DOCKER_TAG -n dev --wait --timeout 5m
                    helm upgrade --install movie-service charts/ -f charts/values-movie.yaml --set image.tag=$DOCKER_TAG -n dev --wait --timeout 5m
                    kubectl apply -n dev -f k8s/nginx-configmap.yaml -f k8s/nginx-deployment.yaml
                    sed "s+nodePort:.*+nodePort: 30010+" k8s/nginx-service.yaml | kubectl apply -n dev -f -
                    kubectl rollout status deployment/nginx -n dev --timeout=120s
                    curl -sf --retry 10 --retry-delay 3 --retry-all-errors -o /dev/null http://localhost:30010/api/v1/movies/docs
                    curl -sf --retry 10 --retry-delay 3 --retry-all-errors -o /dev/null http://localhost:30010/api/v1/casts/docs
                    '''
                }
            }
        }

        stage('Deploiement en qa') {
            environment {
                KUBECONFIG = credentials("config")
            }
            steps {
                script {
                    sh '''
                    for f in k8s/*-db-*.yaml; do kubectl apply -n qa -f $f; done
                    helm upgrade --install cast-service charts/ -f charts/values-cast.yaml --set image.tag=$DOCKER_TAG -n qa --wait --timeout 5m
                    helm upgrade --install movie-service charts/ -f charts/values-movie.yaml --set image.tag=$DOCKER_TAG -n qa --wait --timeout 5m
                    kubectl apply -n qa -f k8s/nginx-configmap.yaml -f k8s/nginx-deployment.yaml
                    sed "s+nodePort:.*+nodePort: 30011+" k8s/nginx-service.yaml | kubectl apply -n qa -f -
                    kubectl rollout status deployment/nginx -n qa --timeout=120s
                    curl -sf --retry 10 --retry-delay 3 --retry-all-errors -o /dev/null http://localhost:30011/api/v1/movies/docs
                    curl -sf --retry 10 --retry-delay 3 --retry-all-errors -o /dev/null http://localhost:30011/api/v1/casts/docs
                    '''
                }
            }
        }

        stage('Deploiement en staging') {
            environment {
                KUBECONFIG = credentials("config")
            }
            steps {
                script {
                    sh '''
                    for f in k8s/*-db-*.yaml; do kubectl apply -n staging -f $f; done
                    helm upgrade --install cast-service charts/ -f charts/values-cast.yaml --set image.tag=$DOCKER_TAG -n staging --wait --timeout 5m
                    helm upgrade --install movie-service charts/ -f charts/values-movie.yaml --set image.tag=$DOCKER_TAG -n staging --wait --timeout 5m
                    kubectl apply -n staging -f k8s/nginx-configmap.yaml -f k8s/nginx-deployment.yaml
                    sed "s+nodePort:.*+nodePort: 30012+" k8s/nginx-service.yaml | kubectl apply -n staging -f -
                    kubectl rollout status deployment/nginx -n staging --timeout=120s
                    curl -sf --retry 10 --retry-delay 3 --retry-all-errors -o /dev/null http://localhost:30012/api/v1/movies/docs
                    curl -sf --retry 10 --retry-delay 3 --retry-all-errors -o /dev/null http://localhost:30012/api/v1/casts/docs
                    '''
                }
            }
        }

        // ------------------------------------------------------------------
        // 6. Production : uniquement sur master, et après validation manuelle
        // ------------------------------------------------------------------
        stage('Deploiement en prod') {
            when {
                branch 'master'      // fonctionne grâce au job Multibranch (BRANCH_NAME)
            }
            environment {
                KUBECONFIG = credentials("config")
            }
            steps {
                // Validation manuelle, abandon automatique après 15 minutes (cours V-H)
                timeout(time: 15, unit: "MINUTES") {
                    input message: 'Do you want to deploy in production ?', ok: 'Yes'
                }
                script {
                    sh '''
                    for f in k8s/*-db-*.yaml; do kubectl apply -n prod -f $f; done
                    helm upgrade --install cast-service charts/ -f charts/values-cast.yaml --set image.tag=$DOCKER_TAG -n prod --wait --timeout 5m
                    helm upgrade --install movie-service charts/ -f charts/values-movie.yaml --set image.tag=$DOCKER_TAG -n prod --wait --timeout 5m
                    kubectl apply -n prod -f k8s/nginx-configmap.yaml -f k8s/nginx-deployment.yaml
                    sed "s+nodePort:.*+nodePort: 30013+" k8s/nginx-service.yaml | kubectl apply -n prod -f -
                    kubectl rollout status deployment/nginx -n prod --timeout=120s
                    curl -sf --retry 10 --retry-delay 3 --retry-all-errors -o /dev/null http://localhost:30013/api/v1/movies/docs
                    curl -sf --retry 10 --retry-delay 3 --retry-all-errors -o /dev/null http://localhost:30013/api/v1/casts/docs
                    '''
                }
            }
        }
    }
}
