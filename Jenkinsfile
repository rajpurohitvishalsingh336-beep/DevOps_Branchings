pipeline{
    agent any
    stages{
        stage('Build'){
            steps{
                git branch:'main',
                    url:'https://github.com/rajpurohitvishalsingh336-beep/DevOps_Branchings.git'
                sh 'javac hello.java'
            }
        }
        stage('test'){
            steps{
                echo 'testing the java application'
                sh 'java hello'
            }
        }
        stage('deploy'){
            steps{
                echo 'deployed successfully'
            }
        }
    }
}
