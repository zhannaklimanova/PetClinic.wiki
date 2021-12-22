> **Applications of testing techniques used for developing the quality assurance test suite for various components and layers of the application.** This section contains an overview of the various testing techniques used 

## Exploratory Testing
The very first testing technique used for the project was a freestyle exploratory testing. The 2 hour predefined time-boxed testing session occurred on 01/11/2021 in which one person was screen sharing the PetClinic web application, while others suggested test cases and took notes.

### Session Notes
#### Charter
1. Familiarize the team members with the basic functionality of the PetClinic application.
2. Identify capabilities and areas of potential instability of the features.  
3. Test the various API commands and observe expected outputs with the Postman API platform.
4. Document and design a high-level list of test cases for the test suite.

#### Area:
The targeted endpoints will be GET and POST REST API requests. 

#### Environment:
Operating System: x86_64 Ubuntu Linux
Java openjdk version: "11.0.11" 2021-04-20
OpenJDK Runtime Environment: build 11.0.11+9-Ubuntu-0ubuntu2.20.04


#### Start Time:
19h00 01/11/2021

#### Testers:
Zhanna Klimanova: zhanna.klimanova@mail.mcgill.ca <br/>
Yacine Bouadi: yacine.bouadi@mail.mcgill.ca  <br/>
Mohamed Mohamed: mohamed.mohamed5@mail.mcgill.ca  <br/>
Ruixin Su: ruixin.su@mail.mcgill.ca <br/>
Linwei Yuan: linwei.yuan@mcgill.ca <br>

#### Duration:
120 minutes

#### Issues/Concerns:
- Creating a particularly large amount of pet, owner, visit, and vet objects will slow down the system.

#### Testing Ideas:
Based on the exploratory session, the following test ideas were derived:

- Generate large amounts of owner and pet object data to stress test the system -> [Actual performance test cases derived from this idea](https://github.com/McGill-ECSE429-Fall2021/project-test-08/blob/master/src/test/java/org/springframework/samples/petclinic/performance/PerformanceTests.java).
- Automate the API testing process with MockMVC Spring MVC test framework -> [Actual controller test cases derived from this idea](https://github.com/McGill-ECSE429-Fall2021/project-test-08/tree/master/src/test/java/org/springframework/samples/petclinic/controller). 


## Black Box Techniques for API Testing
The second testing technique used for the project was boundary value analysis. Although this technique was not implemented in all its glory with appropriate graphs and models, the general idea was applied when designing the API level test suite. In particular, the tests were derived based on the possible extreme values that could occur while calling CRUD operations. 

Since there was only GET and POST requests, it was determined that each endpoint must be called with the nominal values (ones that will pass), extreme cases (valid/non-existent inputs), and null inputs. It was decided that for the sake of time, out of the `min, min+, nom, max-, max` conventional boundary analysis inputs only 3 would be considered: `min, nom, max`. The full set of test cases can be observed in following table.


## White Box Techniques for API Testing
The testing technique used for the project was white box testing control flow-oriented approach. The first stage of the testing technique involved setting [code coverage goals](https://github.com/McGill-ECSE429-Fall2021/project-test-08/wiki/Test-Plan#test-coverage-objectives) for the methods, lines, and branches on the unit, integration, and API test levels. After setting the coverage goals, the preliminary test methods were written out for each test level. It was decided that for each method, the tester must ensure that all if/else statements, for loops, and exceptions were tested. 

### Preliminary Test Suite
Note that during test development, some of these methods may have been removed or more methods have been added to increase method, line, and branch coverage. All tests can be found by navigating to the respective test folder in the project repository.

