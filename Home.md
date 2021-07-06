Welcome to the kafka-windowcount wiki!

The steps for creating this project are:

Create with [Spring Initializr](https://start.spring.io/) a proyect with this options

<img width="1286" alt="Screen Shot 2021-07-06 at 15 55 38" src="https://user-images.githubusercontent.com/47505345/124652589-a7ee9180-de72-11eb-816a-275b89d731b4.png">


1. Create a [Data Model](https://github.com/silvericedan/kafka-windowcount/commit/6e2c1c972c70befc454ad7e98396919154a5e9ac)
2. Create your business logic
3. Define your [Input-Output Channels](https://github.com/silvericedan/kafka-windowcount/commit/70191a271eada4f22298427f6e343dd197c2b875)      
In this case, we define a consumer timestamp extractor Bean "invoiceTimesExtractor", to extract the time from the message record and define the time window.
4. Create your [Binding Interface](https://github.com/silvericedan/kafka-windowcount/commit/0a2fefdf87f0fb709217eb799258e30bd7e39196)
5. Create your [Listener Method](https://github.com/silvericedan/kafka-windowcount/commit/4f017306135c37dacfdc6ce0ca85edfeb5ad37ff)