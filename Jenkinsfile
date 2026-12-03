pipeline {
    agent any

    stages {
        stage('Clone-Repo') {
	    	steps {
	        	checkout scm
	    	}
        }
	stage('Build') {
		steps {
			sh 'mvn install'
		}
	}	
 
	stage ('Compile'){
	        steps {
			sh 'mvn clean compile'
                }
	}

	stage('Run Tests') {
	    steps {
	       sh 'mvn test'
	    }
	}

        stage('Package as WAR') {
            steps {
                sh 'mvn package'
            }
        }
	stage('Deployment') {
	   steps {
		sh 'scp target/flipkarts.war root@172.31.33.141:/root/tomcat/apache-tomcat-10.1.62/webapps'
	}
    }
		stage('start tomcat'){
			steps {
				sh 'ssh root@172.31.33.141 "/root/tomcat/apache-tomcat-10.1.62/bin/startup.sh"'
			}
		}
}
}
