This page contains general information and guides pertaining to setting up and working in the test environment.

## Setting Up The Testing Environment in WebStorm
The test environment will be a combination of the Jest, Enzyme, and Sinon testing frameworks. The following steps will explain how to configure WebStorm to work with these three frameworks.

#### Step 1: 'npm install' Packages
In the WebStorm Terminal run the following commands to install the necessary packages.

    npm install enzyme enzyme-adapter-react-16 jest react-test-renderer sinon
    npm install @types/enzyme @types/enzyme-adapter-react-16 @types/jest @types/react-test-renderer @types/sinon

#### Step 2: Click on 'Edit Configurations'
[[images/TestEnv/TestEnv_Step2.PNG]]

#### Step 3: Click on '+' and select 'Jest'
[[images/TestEnv/TestEnv_Step3.PNG]]

#### Step 4: Select 'react-scripts' and click 'OK'
[[images/TestEnv/TestEnv_Step4.PNG]]

#### Step 5: Run Tests
You will now be able to run tests by selecting 'All Tests' from the configuration dropdown and pressing the green play button. 

[[images/TestEnv/TestEnv_Step5.PNG]]

The test results will be shown in the console.

[[images/TestEnv/TestEnv_Step5_2.PNG]]