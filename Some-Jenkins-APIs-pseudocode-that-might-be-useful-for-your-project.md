The following is from a class message from the professor of the same title, with line breaks double for clarity



public void perform(Run<?, ?> run, FilePath workspace, Launcher launcher, TaskListener listener) {



listener.getLogger().println("Running my plugin...");



//Get current test results

//Also look up AbstractTestResultAction

AggregatedTestResultAction currentTestResults = run.getAction(AggregatedTestResultAction.class);



//retrieve the test results 

List<AggregatedTestResultAction.ChildReport> currentResults = currentTestResults.getResult();





//iterate through the result of each test

for(int i = 0; i < currentResults.size(); i++)

{



//obtain the report of a test	

AggregatedTestResultAction.ChildReport child = currentResults.get(i);



//retreive the test result

TestResult currentTestResultChild = (TestResult)child.result;



//get the passed tests 

ArrayList<TestResult> currRes = ((ArrayList<TestResult>)currentTestResultChild.getPassedTests());



//iterate through each passed test

for(int j = 0; j < currRes.size(); j++)

{

//obtain the status of the test in current build

TestResult currentTestResChild = currRes.get(j);



//obtain the status of the test in previous build

TestResult previousTestResChild = currRes.get(j).getPreviousResult();

}



}



//obtain the information from previous build

Run<?, ?> previousBuiltBuild = run.getPreviousBuiltBuild();





// try to read the test suite file from the workspace

InputStream inputStream = workspace.child(testSuiteFile).read();



}

}