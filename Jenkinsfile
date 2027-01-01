	
	pipeline {
agent any
stages {
stage('Build') {
steps {
echo 'Building the project...'
sh 'uname -a && date'
}
}
stage('Test') {
steps {
echo 'Running checks...'
sh 'whoami && pwd'
}
}
stage('Deploy') {
steps {
echo 'Deploying application...'
}
}
}
post {
success {
echo 'Pipeline finished successfully.'
}
failure {
echo 'Pipeline failed. Check Console Output.'
}
}
}
