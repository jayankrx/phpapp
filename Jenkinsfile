pipeline {

    agent any

    environment {
        AWS_REGION = "us-west-2"
        ECR_REPO = "880882846543.dkr.ecr.us-west-2.amazonaws.com/aws14"
        IMAGE_TAG = "${BUILD_NUMBER}"
    }

    stages {

        stage('Build Docker Image') {
            steps {
                sh '''
                docker build -t ${ECR_REPO}:${IMAGE_TAG} .
                '''
            }
        }


        stage('Login to ECR') {
           steps {
               sh '''
               aws ecr get-login-password --region ${AWS_REGION} | \
               docker login --username AWS --password-stdin 880882846543.dkr.ecr.us-west-2.amazonaws.com
               '''
    }
}


        stage('Push Image to ECR') {
            steps {
                sh '''
                docker push ${ECR_REPO}:${IMAGE_TAG}
                '''
            }
        }


        stage('Deploy to Kubernetes') {
    steps {
        sh '''
        helm upgrade phpapp ./helm/phpapp \
          --set image.repository=${ECR_REPO} \
          --set image.tag=${IMAGE_TAG}
        '''
    }
}


        stage('Verify Deployment') {
            steps {
                sh '''
                kubectl get pods
                kubectl get svc
                '''
            }
        }
    }
}
