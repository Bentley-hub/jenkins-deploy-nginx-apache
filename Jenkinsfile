pipeline {
    agent any
    
    stages {
        stage('Create  directory for the WEB Application')        
       {
            steps {
                //First, drop the directory if exists
                sh 'rm -rf "${WORKSPACE}/app-web"'
                //Create the directory
                sh 'mkdir -p "${WORKSPACE}/app-web"'              
            }
        }
        stage('Drop the containers'){   
             steps {
            echo 'droping the container...'
            sh 'docker rm -f app-web-apache || true'
            sh 'docker rm -f app-web-nginx || true'
            }
        }
        //Creating the containers in Parallel
        stage('Create the containers in Parallel') {
            parallel{
                stage('Create the Apache container')
                {           
                    steps {
                    echo 'Creating the Apache Container...'
                    sh 'docker run -dit --name app-web-apache -p 9100:80 httpd'
                    sh 'docker cp "${WORKSPACE}/web/." app-web-apache:/usr/local/apache2/htdocs/'
                    }
                }
                stage('Create the Nginx container') {
                   steps {
                   echo 'Creating the Apache container...'
                   sh 'docker run -dit --name app-web-nginx -p 9200:80 nginx'
                   sh 'docker cp "${WORKSPACE}/web/." app-web-nginx:/usr/share/nginx/html/'       
                   }
                }       
            }   
        }
        //Copy the application   
        stage('Copy the web application to the container directory') {
            steps {
                echo 'Copying web application...'             
                sh 'cp -r web/* /home/jenkins/app-web'
            }
        }
    }

    post {              
        success {
        // One or more steps need to be included within each condition's block.
          echo 'The deployment in Nginx and Apache has worked'
          archiveArtifacts allowEmptyArchive: true, artifacts: 'web/*', followSymlinks: false
          cleanWs()         
       }
       failure {
        // One or more steps need to be included within each condition's block.
        echo 'An error has ocurred in the deploy'       
       }
    }
}