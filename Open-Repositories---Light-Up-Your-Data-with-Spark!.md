Slide Deck:[ https://docs.google.com/presentation/d/1YlrHXmSqVjT0P0M9yQr7YA3KZg6868a_CVfNI6uK7BI/edit?usp=sharing](https://docs.google.com/presentation/d/1YlrHXmSqVjT0P0M9yQr7YA3KZg6868a_CVfNI6uK7BI/edit?usp=sharing)
 
**Personal Intro:**

Hi everyone, I’m Amy Wieliczka. This is Lighting Up Your Data with Spark – Fast, Repeatable, Iterable ETL. I’m a software developer for the California Digital Library in the Publishing, Archives, and Digitization group. These are my details here in the corner. My colleague Barbara unfortunately cannot be here today but she and I are leading the development of a project called Rikolti – Esperanto meaning ‘to harvest’ – and the means by which I am here speaking about big data.
 
**Talk Intro:**

Today, I would like to spend some time analyzing this term “big data” using the RIkolti project as a study for the kinds of big data we might encounter. If nothing else, I would like you all to leave this presentation feeling more confident in your engagement with large and complex datasets. This is a developer track talk, so while I intend to situate Rikolti within the work we do at CDL, I will spend most of my time discussing different kinds of big data, and the specific engineering tools we’re employing in the Rikolti project to work with this data. I’ll be sharing my slides after the talk, and there should be some time for questions at the end, but also please don’t hesitate to find me later here at Open Repositories.
 
**Big Data Definition:**

So what exactly is big data? Is big data as large as an elephant? Maybe it’s lots of elephants. Maybe it’s the number of data points required to get a realistic 3d rendering of an elephant. You might have big data if…
-       Your data doesn’t fit on your laptop.
-       You can’t load all your data into excel.
-       Your data grows much faster than you can read and make sense of it.
-       Your data defies naïve approaches in understanding, analyzing, and using your data.
-       The classic big data definition often returns to the three Vs: your data can be described as having Volume, Velocity, and Variety
 
**Calisphere & Rikolti:**

This is Calisphere. Calisphere is a discovery layer for over 2 million records from hundreds of cultural heritage organizations across the state of California. These records constitute Calisphere’s big data. Calisphere is the part of things that’s very exciting to look at. Behind Calisphere exists an aggregation layer that harvests metadata and thumbnail images of digital assets from all of Calisphere’s partner organizations. It is much less exciting to look at, but does all the heavy lifting to make Calisphere possible. Our existing aggregation layer takes a very long time to run, has very brittle error handling, is hard to maintain, and the resulting metadata is difficult to reason about and trace through the transformation pipeline.
 
**Rikolti More Specifically:**

This slide is a little blank because Rikolti is still *very* much in active development – we’re currently scaling up our prototype architecture. Rikolti is Calisphere’s new aggregation layer – it’s designed, first and foremost, to be modular and fast in handling increasingly large and diverse data sets.
 
Rikolti, generally speaking, has to do 3 things with Calisphere’s big data:
1.     Fetch data from our partner institutions
2.     Map data to our standard metadata schema, normalizing it and enhancing it as we go
3.     Index data to make it easily searchable
 
I’m glossing over a few of the details but this is the general idea. I’m going to describe how Calisphere’s data is big data, some challenges we’ve encountered in working with that data, and some of the tools we’ve used to tackle those challenges.
 
**The Velocity of Big Data**

The classic example of a velocity ‘big data’ problem is log files growing too quickly to make sense of. In our case, our velocity problem isn’t a problem of too much data too quickly, but a problem of not enough data fast enough. Our harvesting system is limited by how quickly we can hit a partner institution’s API across the network. We’re crawling a lot of data from a lot of different systems. ­
 
We work to solve this problem with a serverless, highly parallelized fetching architecture on AWS Lambda. AWS Lambda is a serverless event-driven compute service. Rikolti’s fetchers are stateless iterators implemented in python. All the fetcher must do is hit an institution's API, stash the result in s3, and increment to get the next page of results. Our fetcher actually kicks off a new lambda for each page of data fetched. We send our lambda function a JSON payload like this, it goes and fetches the first page, and then it kicks off a new lambda with a JSON payload containing the necessary information to fetch the next page.
 
Because there is a 1:1 relationship between lambda instance and a particular page of data from the source institution’s API, reasoning about anything that goes wrong is extremely straightforward, and we can even pick right back up where we left off by writing the appropriate JSON payload.
 
It used to take days to re-harvest all of Calisphere’s collections from the Online Archive of California, but I can now harvest them all in less than 10 minutes – each page of each collection running in parallel on separate AWS Lambda instances. AWS Lambda’s event driven serverless architecture means we don’t even have to maintain a queue, or do any provisioning, scaling, or maintenance over a worker fleet.
 
**The Variety of Big Data**

Our data fits the classic Big Data definition of Variety very cleanly. There is a proliferation of metadata models – Dublin Core for example – metadata formatting – OAI-PMH for example – and metadata practices – where one collection might use the spatial field one way, while another collection uses it another. We have no control over the metadata we harvest, and yet we need to map that variety of metadata to one unified schema to prepare it for indexing.
 
We’re working to solve this problem with AWS Glue and Apache Spark. Spark has its history in what is maybe the original big data problem: crawling the internet and creating a search engine over it. Way back in the beginning, some engineers at Google wrote three papers describing a distributed file system across a cluster, the MapReduce framework, and Big Table to handle scalable distributed storage of structured data. This inspired Yahoo to build Hadoop. The Hadoop ecosystem became quite complex, however, and finally some researchers who had previously worked on Hadoop MapReduce wanted to make something simpler and faster and built Spark.
 
MapReduce is a parallel programming paradigm based on functional programming for large-scale processing of distributed data. More simply, MapReduce sends computation code to the data, rather than bringing data to your application, reducing network traffic and keeping most I/O local to disk, significantly speeding up computation. Workers in the cluster map and reduce the intermediate computations and write the final output to distributed storage.
 
Spark takes advantage of today’s commodity servers with cheap memory, multiple cores, and efficient multithreading to support in-memory storage for intermediate results of map-reduce. It builds queries as directed acyclic graphs that can usually be decomposed into tasks executed in parallel. All the while, Spark provides a fundamental abstraction called the Resilient Distributed Dataset (RDD) along with a higher-level abstraction layer called the DataFrame – each have a straightforward API of transformations and actions as operations on the underlying RDD. Spark is written in Scala and offers easy composable APIs in multiple languages: Scala, Java, Python, SQL, and R.
 
Spark furthermore supports other workflows with the SparkSQL module that provides interactive SQL-like queries, the machine learning module provides APIs for machine learning, the Structured Streaming module provides APIs for interacting with real-time data, and the GraphX module allows for graph processing. Finally, Spark decouples storage and computation, so you can use Spark to read data stored in all kinds of different sources – Apache Hadoop, Apache Cassandra, Apache HBase, MongoDB, Apache Hive, RDBMSs, and even Amazon s3.
 
Which brings me back to Rikolti. For Rikolti, we use AWS Glue and Spark to read data out of Amazon s3. AWS Glue is essentially a small wrapper around Spark. Given an s3 bucket, Glue can crawl data stored in serialized formats such as json or parquet to populate what is called the Glue Data Catalog. Glue + Spark have some powerful schema inference tools available, and the Glue Data Catalog will automagically produce a table schema for the data it has crawled. Once we’ve crawled our fetched metadata, we can then run Glue jobs over that metadata. 
In a Glue job, you can load data from the Glue Data Catalog into what’s called a DynamicFrame - the Glue DynamicFrame is a wrapper around the Spark DataFrame and adds a few new features. In our case, we’re particularly interested in the ChoiceType schema column type which is the column type inferred when no other column type is readily obvious. Glue also provides a transformation, ‘resolve_choice’, to help Glue understand what to do with these ChoiceType columns. I’m going to discuss this a bit more later, but I did want to touch on it here - the code sample shows what it might look like to resolve_choice for the identifier field type. 

It’s easy to convert from the Glue DynamicFrame to a Spark DataFrame, from which we primarily use the SparkSQL module to select the pieces of data we want from the source metadata and map that data to the target field.
 
Ultimately, Spark is not magic, and we still need to write many, many different mappers that process a huge variety of schemas. We’ve actually been running into some issues in this area as we scale out our prototype, which I’ll touch on more later. But by inspecting the data we have with Glue, and using this highly distributed and parallelized framework, we’re able to run jobs over large amounts of data very quickly and make iterative progress on our mappers with real results over real data – not just some sample subset.
 
**The Volume of Big Data**

Volume is probably the easiest quality of Big Data to understand – does this dataset fit on my computer? Can I load it into Excel without turning my computer into a heat source? Volume is what prompts us to store data in distributed clusters to begin with and is what begs the question: how do we now perform computation over data distributed across a cluster? How do we come to understand that data? From a purely volume perspective, Calisphere’s data is honestly quite modest at 2 million records. For Rikolti, we solve two different kinds of volume problems: storage and search.
 
For search, we load our data from s3 into an ElasticSearch index – or, more accurately, AWS’ OpenSearch service (we’ve really bought full in to AWS services). OpenSearch allows us to search, facet, and make sense of our data. OpenSearch allows for boosting particular fields, and writing complex queries against the indexed data.

For storage, we store all our data in s3. We have an s3 data lake – that is, raw, unstructured data – fetched from contributing institutions. We call this data our “vernacular metadata” because it is stored in the vernacular of the contributing institution with very minimal processing applied. This allows us to iterate on mappings without having to hit external APIs all over again.
 
We also store the output of our Glue jobs in an s3 data warehouse – that is structured, mapped metadata in a consistent schema. Our data lake and our data warehouse functionally look very similar – they even live in the same s3 bucket, but just have different prefixes. The only difference between a data lake and a data warehouse is that a data warehouse stores structured, processed data, while a data lake holds raw, unprocessed data.
 
**Recap**

So far, we’ve covered some key properties of data - volume, variety, and velocity - some architectural techniques for dealing with data - distributed storage, serverless computation, and mapreduce parallelization - and some great tools in AWS for work working with data: s3 as distributed storage, AWS Lambda as serverless compute - I’d like to take a moment to mention Fargate as containerized serverless compute as well - and Glue, and Spark for highly parallelized data processing, and lastly ElasticSearch and OpenSearch for indexing data. 

**Current Challenges and Next Steps**

These are all great tools, but there are still complexities. Currently, as we scale out our Rikolti prototype to handle a greater variety of data sources, we’re grappling with issues in our Glue mapping layer.

For one, we harvest a lot of XML and Spark doesn’t handle XML out of the box, so we have some serialization issues converting our records to JSON. Our metadata records often include nested structures, and while Spark does handle nested structures, if, for example, one record expresses title as a string, another record expresses title as an array of strings, and a third record expresses title as an array of dictionaries, Spark’s schema inference magic infers the title field to be a string field, complete with brackets and curly braces as part of the string. That Glue ChoiceType field I mentioned does help with this issue somewhat, but all ChoiceTypes must be resolved before converting the DynamicFrame to a DataFrame, requiring schema introspection deep into nested structures for all the ChoiceTypes before performing any other mapping or transformations. 

This variance is magnified across collections using the same mapper – perhaps one collection is internally consistent in expressing title as an array of strings, but another collection consistently expresses title as an array of dictionaries. If these two collections try to use the same mapper, one of the mapping jobs will fail. Spark’s schema inference is quite powerful, but schema introspection – especially deep into nested structures – in order to handle each of these cases differently in the mapping logic is like trying to run up a sand dune. We suspect we’ll need some additional pre- and possibly post-processing on our data to help handle these variances and might need to spend a bit of time re-thinking the details of our approach.
 
Big data has also caused me to think about testing in an entirely different way. While much of our metadata follows common metadata models like Dublin Core or Marc, the specific variations in how data is expressed in various APIs or through various different serialization processes produces so much variance that we almost need 2 million unit tests to test the edge cases of our mappers that exist to map 2 million objects. That’s maybe a smidge hyperbolic, but I’m thinking a lot more about integration testing – testing the resulting output of our Rikolti mappers against the resulting output of our existing aggregation layer (which has already been QA tested by our contributing institutions as we harvested it). 

One of the key things I’ve learned in building Rikolti is that there are many different ways to classify your data and your data problems. In order to start to identify tools to solve your problem, you must do the work to understand precisely what kind of data problem you have.
 
Thank you all so much, I believe we have a few minutes remaining for questions, and a link to this slide deck along with a transcript of this talk will be available on the Rikolti GitHub Wiki shortly.