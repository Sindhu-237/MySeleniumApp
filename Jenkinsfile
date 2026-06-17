pipeline{
	agent any
	
	tools{
		maven 'Maven'
	}
	stages{
		stage('Checkout'){
			steps{
				git branch:'master',url:'https://github.com/Sindhu-237/MySeleniumApp.git'
			}
		}
		stage('Build'){
			steps{
				sh'mvn clean package'
			}
		}
		stage('Archive'){
			steps{
				archiveArtifacts artifacts:'target/*.jar',fingerprint:true
			}
		}
		stage('Deploy'){
			steps{
				sh'mvn clean package'
			}
		}
	}
	post{
		success{
			echo'Build Success'
		}
		failure{	
			echo'Build Failure'
		}
	}
}
