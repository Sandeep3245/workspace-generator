pipeline{
    agent any

    parameters {
        string(name: 'DEVELOPER_NAME', defaultValue: 'John Doe', description: 'Name of the developer')
        string(name: 'PROJECT_NAME', defaultValue: 'MyProject', description: 'Name of the project')
    }
       stages {
        stage('setup') {
            steps {
                      bat '"C:\\Program Files\\Git\\bin\\bash.exe" -c "chmod +x setup.sh && ./setup.sh"'
            }
        }
       }
}