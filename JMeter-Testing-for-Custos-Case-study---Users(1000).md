## JMeter Testing for Custos Case study

### Mock data for testing

Generate Mock data from sources such as [Mockaroo](https://mockaroo.com). 

The User data we generated was as follows:
![Mockaroo User Data](https://raw.githubusercontent.com/airavata-courses/orion/a4-documents/documents/custos_testing/mockaroo_users.png)

### Add Users 

We changed to 1000 users and with a ramp-up period of 5 seconds which is half of the previous ramp-up period to see how the system fares.

We noticed a lot higher failure rate (97.%). Only the first few requests passed, and with the rest of them failing, this was unexpected.

![Add Users Response](https://raw.githubusercontent.com/airavata-courses/orion/a4-documents/documents/custos_testing/add_1000/add_01.png)

![Add Users Response](https://raw.githubusercontent.com/airavata-courses/orion/a4-documents/documents/custos_testing/add_1000/add_02.png)

![Add Users Response](https://raw.githubusercontent.com/airavata-courses/orion/a4-documents/documents/custos_testing/add_1000/add_03.png)

![Add Users Response](https://raw.githubusercontent.com/airavata-courses/orion/a4-documents/documents/custos_testing/add_1000/add_04.png)

### Enable Users

We enabled 1000 users with 5 seconds of ramp-up period. We received a very high error rate.

![Enable Users - Response](https://raw.githubusercontent.com/airavata-courses/orion/a4-documents/documents/custos_testing/enable_1000/enable_01.png)

![Enable Users - Summary Report](https://raw.githubusercontent.com/airavata-courses/orion/a4-documents/documents/custos_testing/enable_1000/enable_02.png)

![Enable Users - View Results](https://raw.githubusercontent.com/airavata-courses/orion/a4-documents/documents/custos_testing/enable_1000/enable_03.png)


![Enable Users - View Results](https://raw.githubusercontent.com/airavata-courses/orion/a4-documents/documents/custos_testing/enable_1000/enable_04.png)


### Disable Users

We disabled 10 users with 10 seconds of ramp-up period. We were able to receive a 100% success rate.

![Disable Users - Response](https://raw.githubusercontent.com/airavata-courses/orion/a4-documents/documents/custos_testing/disable_1000/disable_01.png)

![Disable Users - Summary Report](https://raw.githubusercontent.com/airavata-courses/orion/a4-documents/documents/custos_testing/disable_1000/disable_02.png)

![Disable Users - View Results](https://raw.githubusercontent.com/airavata-courses/orion/a4-documents/documents/custos_testing/disable_1000/disable_03.png)

![Disable Users - View Graph Results](https://raw.githubusercontent.com/airavata-courses/orion/a4-documents/documents/custos_testing/disable_1000/disable_04.png)


