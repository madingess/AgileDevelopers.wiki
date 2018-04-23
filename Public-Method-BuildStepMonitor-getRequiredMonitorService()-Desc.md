### A conversation between me and Dr. Yu:

# My Message

Greetings Dr. Yu, my group has been having difficulty for some time overcoming this one error. The error is as follows: 

[INFO] -------------------------------------------------------------

[ERROR] COMPILATION ERROR : 

[INFO] -------------------------------------------------------------

[ERROR] /home/osal222/.jenkins/workspace/final-project/src/main/java/io/jenkins/plugins/jenkinsTestChecker/TestChecker.java:[44,8] io.jenkins.plugins.jenkinsTestChecker.TestChecker is not abstract and does not override abstract method getRequiredMonitorService() in hudson.tasks.BuildStep


Nothing I've tried seems to work. You can view the TestChecker.java code on our github here:
https://github.com/madingess/AgileDevelopers/blob/master/src/main/java/io/jenkins/plugins/jenkinsTestChecker/TestChecker.javaLinks to an external site.

Please let me know if something sticks out to you. 

Thanks, Michael.


# Her Response

Since you are extending the Recorder. You need to overwrite the following method:

@Override

public BuildStepMonitor getRequiredMonitorService() {

// TODO Auto-generated method stub

return null;

}

Eclipse would do this automatically for you.