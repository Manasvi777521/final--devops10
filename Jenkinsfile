pipeline{
  agent any
  enviroment{
    REGISTRY="localhost:5000"
    IMAGE_NAME="student-demo-app"
  }
  stages{
    stage('1. checkout code'){
      steps{
        checkout scm
      }
    }
    stage('2. application build and test'){
      steps{
        echo "Verifying Python syntax..."
        bat '"C:\\Users\\manasvi\\AppData\\Local\\Programs\\Python\\Python313\\python.exe" app.py'
      }
    }
    stage('3. Build and test docker image'){
      steps{
        echo "Building image tagged with Build #${env.BUILD_NUMBER} and latest..."
        bat "docker build -t ${REGISTRY}/${IMAGE_NAME}:/{BUILD_NUMBER} -t ${REGISTRY}/${IMAGE_NAME}:latest ."
      }
    }
    stage('4. push image to registry'){
      steps{
        echo "Pushing Versioned and Latest tags to registry..."
        bat "docker push ${REGISTRY}/${IMAGE_NAME}:/{BUILD_NUMBER}"
        bat "docker push"${REGISTRY}/${IMAGE_NAME}:latest "
      }
    }
  }
  post{
    success{
      echo "pipeline successded! Image ${REGISTRY}/${IMAGE_NAME}:/{BUILD_NUMBER} is added to local registry."
    }
  }
}
