pipeline{
    agent any
    
    stages{
        stage('Get source code from github using script'){
            steps{
                git branch: 'main',
                url:'https://github.com/triveni19-b/question610.git'
            }
        }
        
        stage('Docker build image'){
            steps{
                sh 'docker build -t myimg .'
            }
        }
        
        stage('run image and deploy container')
        {
            steps{
                sh '''
                    docker stop mycont || true
                    docker rm mycont || true
                    docker run -d -p 8081:80 --name mycont myimg
                '''
            }
        }
    }
}
