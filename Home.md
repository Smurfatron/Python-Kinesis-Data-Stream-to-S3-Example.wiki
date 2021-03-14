# Python Kinesis Data Stream to S3 Example
This example is based in part on A Cloud Guru's [Streaming Data Collection demo](https://github.com/ACloudGuru-Resources/Course_AWS_Certified_Machine_Learning/tree/master/Chapter3).

It gets randomly generated user data from the [Random User API](https://randomuser.me/) and then puts each record in a Kinesis Data Stream.
From that point, there are two pathways demonstrated:
1. Use a Kinesis Data Firehose delivery stream then processes the Data Stream, transform the records using a Lambda (see code in [lambda_function.py](lambda_function.py)), and put them in an S3 bucket
2. Use a Kinesis Data Analytics application to execute a SQL query against the streaming data, then use a Kinesis Data Firehose delivery stream to put the queried subset in an S3 bucket

### NOTES:
1. Using AWS services for this example **will incur costs**, so be sure to delete any the Kinesis Data Streams, Data Firehose or Data Analytics services you spin up when you're done
2. The code in this repo is not necessarily optimized and may not use the best approach but should provide a quick and simple working example

## Example 1:
### Setup the Lambda
1. Create a new Lambda function via the AWS Console:
![](https://github.com/Smurfatron/Python-Kinesis-Data-Stream-to-S3-Example/blob/main/img/AWS-console-lambda-create.png)
2. In the console's code editor, double-click on **lambda_function.py**.
3. Replace all the code with the code from [lambda_function.py](lambda_function.py):
![](https://github.com/Smurfatron/Python-Kinesis-Data-Stream-to-S3-Example/blob/main/img/AWS-console-lambda-copy-code.png)
4. Click **Deploy**
5. Select Test > Configure Test Event
6. Enter an Event name ("BasicTest")
7. Copy the contents of [sample_lambda_event.json](sample_lambda_event.json) to the event body (it's a large chunk of JSON)
8. Click **Create**
9. Click **Test** to confirm the Lambda works

### Setup an S3 Bucket
Create an S3 bucket to receive the data

### Setup the Kinesis Data Stream
Configure the Kinesis Data Stream via the AWS Console:
1. Enter a name
2. Enter a number of shards (1 for testing purposes)
![](https://github.com/Smurfatron/Python-Kinesis-Data-Stream-to-S3-Example/blob/main/img/AWS-console-kinesis-data-stream.png?raw=true)

### Setup the Kinesis Data Firehose delivery stream
Configure a delivery stream to put call the Lambda and  the records in S3:
1. Enter a name
2. Select **Kinesis Data Stream**
3. Select the data stream set up in the previous step
4. Click **Next**
![](https://github.com/Smurfatron/Python-Kinesis-Data-Stream-to-S3-Example/blob/main/img/AWS-console-kinesis-firehose-1.png)
5. Under **Transform source records with AWS Lambda** select **Enabled**
6. Select the Lambda previously created
7. Click **Next**
![](https://github.com/Smurfatron/Python-Kinesis-Data-Stream-to-S3-Example/blob/main/img/AWS-console-kinesis-firehose-2.png)
8. Destination should be **Amazon S3**
9. Select the S3 bucket previously created
10. **Source record S3 backup** should be Disabled for testing
11. Click **Next**
![](https://github.com/Smurfatron/Python-Kinesis-Data-Stream-to-S3-Example/blob/main/img/AWS-console-kinesis-firehose-3.png)
12. Leave all setting on step 4 at their defaults
13. Click **Next**
![](https://github.com/Smurfatron/Python-Kinesis-Data-Stream-to-S3-Example/blob/main/img/AWS-console-kinesis-firehose-4.png)
14. Review then click **Create delivery stream**
![](https://github.com/Smurfatron/Python-Kinesis-Data-Stream-to-S3-Example/blob/main/img/AWS-console-kinesis-firehose-5.png)

### Setup the Test App
<pre>pip install -R requirements.txt</pre>
In [app.py](app.py) scroll down to the <code>if __name__ == '__main__':</code> block and change the following values before running:
 * <code>stream_name</code> (str) is the name of the Kinesis Data Stream previously created.  The app will check to see if the stream exists on the AWS account.  
If not, it will try to create the stream prior to getting the randomly generated user data.
   Example value: <code>'kds-ue1-dev-kinesis-test'</code>
 * <code>count</code> (int) is the number of randomly generated user records it will get from the [Random User API](https://randomuser.me/). Example value: <code>1000</code>


Run/Debug app.py

## Example 2: Kinesis Data Analytics
Configure a Kinesis Data Analytics application to query the streaming data set up in the previous example and put it in an S3 bucket.
1. In the AWS Console > Kinesis > Data Analytics > **Create application**
2. Enter a name, leave the other options as the defaults
3. Click **Create application**
![](https://github.com/Smurfatron/Python-Kinesis-Data-Stream-to-S3-Example/blob/main/img/AWS-console-kinesis-analystic-1.png)
4. CLick **Connect streaming data**
![](https://github.com/Smurfatron/Python-Kinesis-Data-Stream-to-S3-Example/blob/main/img/AWS-console-kinesis-analystic-2.png)
5. Click **Discover schema**
![](https://github.com/Smurfatron/Python-Kinesis-Data-Stream-to-S3-Example/blob/main/img/AWS-console-kinesis-analystic-3.png)
6. The status of the discovery process will update as it progresses:
![](https://github.com/Smurfatron/Python-Kinesis-Data-Stream-to-S3-Example/blob/main/img/AWS-console-kinesis-analystic-4.png)
7. When complete it will display a sample set of the data in the schema structure:
![](https://github.com/Smurfatron/Python-Kinesis-Data-Stream-to-S3-Example/blob/main/img/AWS-console-kinesis-analystic-5.png)
8. Click **Save and continue**
9. Click **Go to SQL editor**
![](https://github.com/Smurfatron/Python-Kinesis-Data-Stream-to-S3-Example/blob/main/img/AWS-console-kinesis-analystic-6.png)
   
10. Click **Yes, start application**
![](https://github.com/Smurfatron/Python-Kinesis-Data-Stream-to-S3-Example/blob/main/img/AWS-console-kinesis-analystic-7.png)
11. Copy and paste the following SQL query (it will extract a simple subset of 
    the streaming data where the user's age is > 21):
   <pre>
CREATE OR REPLACE STREAM "DESTINATION_USER_DATA" (
    first VARCHAR(16), 
    last VARCHAR(16), 
    age INTEGER, 
    gender VARCHAR(16), 
    latitude FLOAT, 
    longitude FLOAT
);
CREATE OR REPLACE PUMP "STREAM_PUMP" AS INSERT INTO "DESTINATION_USER_DATA"

SELECT STREAM "first", "last", "age", "gender", "latitude", "longitude"
FROM "SOURCE_SQL_STREAM_001"
WHERE "age" >= 21;
</pre>
   ![](https://github.com/Smurfatron/Python-Kinesis-Data-Stream-to-S3-Example/blob/main/img/AWS-console-kinesis-analystic-8.png)
11. Click **Save and run SQL** 
![](https://github.com/Smurfatron/Python-Kinesis-Data-Stream-to-S3-Example/blob/main/img/AWS-console-kinesis-analystic-9.png)
12. Results will start to be displayed
13. Click **Close** 
![](https://github.com/Smurfatron/Python-Kinesis-Data-Stream-to-S3-Example/blob/main/img/AWS-console-kinesis-analystic-12.png)
14. To send the results to S3, click **Connect to a destination** 
![](https://github.com/Smurfatron/Python-Kinesis-Data-Stream-to-S3-Example/blob/main/img/AWS-console-kinesis-analystic-13.png)
15. Under Destination select Kinesis Firehose delivery stream, then cLick **Create new** 
![](https://github.com/Smurfatron/Python-Kinesis-Data-Stream-to-S3-Example/blob/main/img/AWS-console-kinesis-analystic-14.png)
16. Enter a name and keep it set to **Direct PUT or other sources**, click **Next** 
![](https://github.com/Smurfatron/Python-Kinesis-Data-Stream-to-S3-Example/blob/main/img/AWS-console-kinesis-analystic-15.png)
17. Under **Transform source records with AWS Lambda** select **Enabled** then select the Node JS Lambda and click **Next** 
![](https://github.com/Smurfatron/Python-Kinesis-Data-Stream-to-S3-Example/blob/main/img/AWS-console-kinesis-analystic-16.png)
18. Leave it set to **Amazon S3**, select a **bucket**, and enter a prefix such as <code>analytics/</code> to put the results in a subfolder, click **Next** 
![](https://github.com/Smurfatron/Python-Kinesis-Data-Stream-to-S3-Example/blob/main/img/AWS-console-kinesis-analystic-17.png)
19. Leave the default settings, click **Next** 
![](https://github.com/Smurfatron/Python-Kinesis-Data-Stream-to-S3-Example/blob/main/img/AWS-console-kinesis-analystic-18.png)
20. Review then click **Create delivery stream**, once it's created you can close the tab to return and the Kinesis Analytics tab 
![](https://github.com/Smurfatron/Python-Kinesis-Data-Stream-to-S3-Example/blob/main/img/AWS-console-kinesis-analystic-19.png)
21. Select the Firehose delivery stream you just created, click **Save and continue** 
![](https://github.com/Smurfatron/Python-Kinesis-Data-Stream-to-S3-Example/blob/main/img/AWS-console-kinesis-analystic-20.png)
22. Assuming data is still flowing through the stream, the processed subset should start to show up in the S3 bucket
