<i>`CloudWatchTimerLambda` is an `abstract` AWS-Lambda Java base class, available as a Maven dependency:  It is currently only available for installing in a Maven repository manually (i.e: using Maven `install-file`).</i>
## Detailed Usage
<ul>
 <li><i>See example of [steps 1-2 below] extending CloudWatchTimerLambda (from Maven dependency): <a href="https://github.com/cellepo/ConcreteCloudWatchTimerExample">https://github.com/cellepo/ConcreteCloudWatchTimerExample</a></i>
</ul>
<ol>
</ul>
 <li>Depend your AWS-Lambda's Maven project on <code>CloudWatchTimerLambda</code> dependency
 <ol>
  <li>Install <a href="https://github.com/cellepo/CloudWatchTimerLambda/releases">CloudWatchTimerLambda jar</a> in repository<br>
   <ul>
    <li>i.e: using <a href="https://maven.apache.org/guides/mini/guide-3rd-party-jars-local.html">mvn install:install-file</a>
   </ul>
  <li>Depend Maven project on <code>CloudWatchTimerLambda</code>:
<pre>
&lt;dependency&gt;
 &lt;groupId&gt;com.filocomune&lt;/groupId&gt;
  &lt;artifactId&gt;CloudWatchTimerLambda&lt;/artifactId&gt;
 &lt;version&gt;0.0.0&lt;/version&gt;
&lt;/dependency>
</pre>
 </ol>
 <li>Extend your AWS-Lambda [Handler] Java class from <code>CloudWatchTimerLambda</code>
  <ol>
   <li>Implement its <code>#process(ScheduledEvent scheduledEvent)</code> method to do your Lambda's job)
  </ol>
  <ul>
   <li>Note: <code>#handle</code> method of the Lambda itself is already implemented <code>final</code> in <code>CloudWatchTimerLambda</code> (<i>not</i> to be overridden)
    <ul>
     <li>[It takes care of timer/disabling]
    </ul>
  </ul>
 <li>Configure your Lambda on AWS
  <ul>
   <li>Upload your Lambda <code>jar</code> file to AWS
   <li>Configure these Environment Variables into your Lambda on AWS:
    <ul>
     <li><code>S3_BUCKET_NAME</code>
      <ul>
       <li>Desired S3 bucket name where storage of expiration time is desired
      </ul>
     <li><code>SCHEDULED_EVENT_RULE_EXPIRY_DURATION_MILLIS</code>
     <ul>
      <li>Desired length of time (in millis) for the Lambda to remain enabled
      <li>Expiration time is the sum of the time that storage of the expiration occurs, plus the above duration
     </ul>
    </ul>
  </ul>
</ol>