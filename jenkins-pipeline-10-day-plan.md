# 10-Day Jenkins Pipeline Learning Plan

## Day 1: Basic Pipeline
**Objective**: Create your first Jenkins Pipeline
**Task**: Create a simple "Hello World" Jenkins Pipeline
**Answer**:
```groovy
// See /day1-basic-pipeline/Jenkinsfile
pipeline {
    agent any
    
    stages {
        stage('Hello') {
            steps {
                echo 'Hello World from Jenkins Pipeline!'
            }
        }
    }
}
```
**Explanation**:
- `pipeline`: Defines a Jenkins Pipeline
- `agent any`: Runs the Pipeline on any available agent
- `stages`: Contains all the stages in the Pipeline
- `stage`: Defines a single stage named 'Hello'
- `steps`: Contains the steps to execute in this stage
- `echo`: Prints a message to the console

## Day 2: Multi-Stage Pipeline
**Objective**: Learn to create a Pipeline with multiple stages
**Task**: Create a Pipeline with Build, Test, and Deploy stages
**Answer**:
```groovy
// See /day2-multi-stage/Jenkinsfile
pipeline {
    agent any
    
    stages {
        stage('Build') {
            steps {
                echo 'Building the application...'
                sh 'echo "Command to compile code would go here"'
            }
        }
        stage('Test') {
            steps {
                echo 'Testing the application...'
                sh 'echo "Command to run tests would go here"'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploying the application...'
                sh 'echo "Command to deploy application would go here"'
            }
        }
    }
}
```
**Explanation**:
- This Pipeline has three stages: Build, Test, and Deploy
- Each stage has its own steps
- `sh` command executes shell commands
- In a real project, you would replace these echo commands with actual build, test, and deploy commands

## Day 3: Environment Variables
**Objective**: Learn to use environment variables in Pipelines
**Task**: Create a Pipeline that uses both global and stage-specific environment variables
**Answer**:
```groovy
// See /day3-environment-vars/Jenkinsfile
pipeline {
    agent any
    
    environment {
        // Global environment variables
        GLOBAL_VAR = 'This is a global variable'
        BUILD_NUMBER = "${env.BUILD_NUMBER}"
    }
    
    stages {
        stage('Environment Variables') {
            environment {
                // Stage-specific environment variables
                STAGE_VAR = 'This is a stage-specific variable'
            }
            steps {
                echo "Global variable: ${GLOBAL_VAR}"
                echo "Stage variable: ${STAGE_VAR}"
                echo "Jenkins-provided variable (build number): ${BUILD_NUMBER}"
                
                // Print all environment variables
                sh 'printenv | sort'
            }
        }
    }
}
```
**Explanation**:
- `environment` at the Pipeline level defines global variables available to all stages
- `environment` at the stage level defines variables only available within that stage
- `env.BUILD_NUMBER` is a built-in Jenkins variable
- Variables can be referenced using `${VARIABLE_NAME}` syntax

## Day 4: Parameters
**Objective**: Learn to parameterize your Pipeline
**Task**: Create a Pipeline that accepts different types of parameters
**Answer**:
```groovy
// See /day4-parameters/Jenkinsfile
pipeline {
    agent any
    
    parameters {
        string(name: 'PERSON', defaultValue: 'Jenkins User', description: 'Who should I greet?')
        choice(name: 'ENVIRONMENT', choices: ['dev', 'staging', 'production'], description: 'Which environment to deploy to?')
        booleanParam(name: 'RUN_TESTS', defaultValue: true, description: 'Should run tests?')
    }
    
    stages {
        stage('Greet') {
            steps {
                echo "Hello ${params.PERSON}!"
            }
        }
        
        stage('Deploy') {
            steps {
                echo "Deploying to ${params.ENVIRONMENT} environment"
            }
        }
        
        stage('Test') {
            when {
                expression { params.RUN_TESTS == true }
            }
            steps {
                echo "Running tests..."
            }
        }
    }
}
```
**Explanation**:
- `parameters` block defines input parameters for the Pipeline
- Three types of parameters: string, choice, and boolean
- Parameters are accessed using `params.PARAMETER_NAME`
- `when` directive with `expression` allows conditional execution based on parameter values

## Day 5: Git Integration and Post Actions
**Objective**: Learn to integrate with Git and use post-build actions
**Task**: Create a Pipeline that checks out code from Git and includes post-build actions
**Answer**:
```groovy
// See /day5-git-and-post/Jenkinsfile
pipeline {
    agent any
    
    stages {
        stage('Checkout') {
            steps {
                // Checkout code from Git repository
                git url: 'https://github.com/example/repo.git', branch: 'main'
                
                // Alternative way using checkout SCM
                // checkout scm
            }
        }
        
        stage('Build') {
            steps {
                echo 'Building...'
            }
        }
    }
    
    post {
        success {
            echo 'Build successful! Notify the team...'
        }
        failure {
            echo 'Build failed! Send alerts...'
        }
        always {
            echo 'Always executed regardless of build result'
            // Clean up workspace
            cleanWs()
        }
    }
}
```
**Explanation**:
- `git` step checks out code from a Git repository
- `post` section defines actions to be run after all stages complete
- Different conditions: `success`, `failure`, `always`
- `cleanWs()` is a built-in step to clean the workspace

## Day 6: Agents
**Objective**: Learn to use different agents for different stages
**Task**: Create a Pipeline that uses different agents for different stages
**Answer**:
```groovy
// See /day6-agents/Jenkinsfile
pipeline {
    agent none
    
    stages {
        stage('Build on Linux') {
            agent {
                label 'linux'
            }
            steps {
                echo 'Building on Linux agent...'
            }
        }
        
        stage('Build on Windows') {
            agent {
                label 'windows'
            }
            steps {
                echo 'Building on Windows agent...'
            }
        }
        
        stage('Build with Docker') {
            agent {
                docker {
                    image 'node:14'
                }
            }
            steps {
                sh 'node --version'
                sh 'npm --version'
            }
        }
    }
}
```
**Explanation**:
- `agent none` at the Pipeline level means no global agent is specified
- Each stage specifies its own agent
- Agents can be specified by label (e.g., 'linux', 'windows')
- Docker agents can be used to run stages inside Docker containers

## Day 7: Parallel Execution
**Objective**: Learn to run stages in parallel
**Task**: Create a Pipeline with parallel stages
**Answer**:
```groovy
// See /day7-parallel/Jenkinsfile
pipeline {
    agent any
    
    stages {
        stage('Parallel Stages') {
            parallel {
                stage('Test on Chrome') {
                    steps {
                        echo 'Running tests on Chrome...'
                        sleep 5
                    }
                }
                stage('Test on Firefox') {
                    steps {
                        echo 'Running tests on Firefox...'
                        sleep 3
                    }
                }
                stage('Test on Edge') {
                    steps {
                        echo 'Running tests on Edge...'
                        sleep 4
                    }
                }
            }
        }
        
        stage('Results') {
            steps {
                echo 'All browser tests completed'
            }
        }
    }
}
```
**Explanation**:
- `parallel` block contains stages that run concurrently
- Each parallel stage has its own steps
- `sleep` simulates work by pausing execution
- Next stage ('Results') waits until all parallel stages complete

## Day 8: Conditional Execution
**Objective**: Learn to conditionally execute stages
**Task**: Create a Pipeline with conditional stages
**Answer**:
```groovy
// See /day8-conditionals/Jenkinsfile
pipeline {
    agent any
    
    environment {
        DEPLOY_TO_PROD = 'false'
    }
    
    stages {
        stage('Build') {
            steps {
                echo 'Building the application...'
            }
        }
        
        stage('Test') {
            steps {
                echo 'Running tests...'
            }
        }
        
        stage('Deploy to Staging') {
            steps {
                echo 'Deploying to staging environment...'
            }
        }
        
        stage('Deploy to Production') {
            when {
                expression { env.DEPLOY_TO_PROD == 'true' }
            }
            steps {
                echo 'Deploying to production environment...'
                // This stage only runs when DEPLOY_TO_PROD is 'true'
            }
        }
        
        stage('Conditional Stage with Multiple Conditions') {
            when {
                allOf {
                    branch 'main'
                    environment name: 'DEPLOY_TO_PROD', value: 'true'
                }
            }
            steps {
                echo 'This stage runs only on main branch when DEPLOY_TO_PROD is true'
            }
        }
    }
}
```
**Explanation**:
- `when` directive controls whether a stage is executed
- `expression` allows for custom boolean expressions
- `allOf` requires all nested conditions to be true
- Conditions can check branch names, environment variables, etc.

## Day 9: Advanced Pipeline Features
**Objective**: Learn about input steps, timeouts, and retries
**Task**: Create a Pipeline with input steps, timeouts, and retries
**Answer**:
```groovy
// See /day9-input-timeout-retry/Jenkinsfile
pipeline {
    agent any
    
    stages {
        stage('Build') {
            steps {
                echo 'Building the application...'
            }
        }
        
        stage('Test') {
            steps {
                echo 'Running tests...'
            }
        }
        
        stage('Deployment Approval') {
            steps {
                // Wait for user input before proceeding
                input message: 'Deploy to production?', ok: 'Deploy'
                echo 'Deployment approved!'
            }
        }
        
        stage('Deploy') {
            steps {
                echo 'Deploying to production environment...'
            }
        }
    }
    
    // Example of timeout and retry
    stages {
        stage('Timeout Example') {
            options {
                timeout(time: 1, unit: 'HOURS') // Set timeout for this stage
            }
            steps {
                echo 'This stage will timeout after 1 hour if not complete'
            }
        }
        
        stage('Retry Example') {
            steps {
                retry(3) { // Try this block up to 3 times
                    echo 'Attempting flaky operation...'
                    // Some potentially failing operation
                }
            }
        }
    }
}
```
**Explanation**:
- `input` step pauses Pipeline execution and waits for user input
- `timeout` option sets a maximum duration for a stage
- `retry` wraps steps that might fail and retries them a specified number of times

## Day 10: Shared Libraries
**Objective**: Learn about Jenkins shared libraries
**Task**: Create a Pipeline that uses a shared library
**Answer**:
```groovy
// See /day10-shared-library/Jenkinsfile
// Example of a Jenkins shared library
// Assume the shared library has been configured in Jenkins

@Library('my-shared-library') _

pipeline {
    agent any
    
    stages {
        stage('Using Shared Library') {
            steps {
                // Call a function from the shared library
                script {
                    def result = sayHello('Jenkins User')
                    echo "Function returned: ${result}"
                    
                    // Using a custom step defined in the shared library
                    customBuildStep()
                    
                    // Using a shared pipeline
                    customPipeline()
                }
            }
        }
    }
}
```
**Explanation**:
- `@Library('my-shared-library') _` imports a shared library
- Shared libraries allow code reuse across multiple Pipelines
- Functions from shared libraries can be called directly
- `script` block allows for more complex Groovy code
- Shared libraries can define custom steps and even entire pipelines

---

This 10-day plan provides a comprehensive introduction to Jenkins Pipeline. Each day builds on the previous day's knowledge, allowing you to gradually master Jenkins Pipeline concepts and techniques.
