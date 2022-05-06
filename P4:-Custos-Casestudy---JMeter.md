## JMeter Testing for Custos Case study

### Mock data for testing

Generate Mock data from sources such as [Mockaroo](https://mockaroo.com). 

The User data we generated was as follows:
![Mockaroo User Data](https://raw.githubusercontent.com/airavata-courses/orion/a4-documents/documents/custos_testing/mockaroo_users.png)

### Add Users 

Our starting point for tests is 10 Users, and with a ramp-up period of 10 seconds. This ensures that the REST endpoint is functional for a series of calls.


We were able to add all 10 users and received a 100% success rate.

![Add Users Response](https://raw.githubusercontent.com/airavata-courses/orion/a4-documents/documents/custos_testing/add_users/add_users_01.png)

![Add Users - Summary Report](https://raw.githubusercontent.com/airavata-courses/orion/a4-documents/documents/custos_testing/add_users/add_users_03.png)

![Add Users - View Results](https://raw.githubusercontent.com/airavata-courses/orion/a4-documents/documents/custos_testing/add_users/add_users_04.png)



### Enable Users

We enabled 10 users with 10 seconds of ramp-up period. We were able to receive a 100% success rate.

![Enable Users - Response](https://raw.githubusercontent.com/airavata-courses/orion/a4-documents/documents/custos_testing/enable_users/enable_01.png)

![Enable Users - Summary Report](https://raw.githubusercontent.com/airavata-courses/orion/a4-documents/documents/custos_testing/enable_users/enable_02.png)

![Enable Users - View Results](https://raw.githubusercontent.com/airavata-courses/orion/a4-documents/documents/custos_testing/enable_users/enable_03.png)



### Disable Users

We disabled 10 users with 10 seconds of ramp-up period. We were able to receive a 100% success rate.

![Disable Users - Response](https://raw.githubusercontent.com/airavata-courses/orion/a4-documents/documents/custos_testing/disable_users/disable_01.png)

![Disable Users - Summary Report](https://raw.githubusercontent.com/airavata-courses/orion/a4-documents/documents/custos_testing/disable_users/disable_02.png)

![Disable Users - View Results](https://raw.githubusercontent.com/airavata-courses/orion/a4-documents/documents/custos_testing/disable_users/disable_03.png)



### Get Users

We requested the details of 10 users with 10 seconds of ramp-up period. We were able to receive a 100% success rate.

![Get Users - Response](https://raw.githubusercontent.com/airavata-courses/orion/a4-documents/documents/custos_testing/get_users/get_01.png)

![Get Users - Summary Report](https://raw.githubusercontent.com/airavata-courses/orion/a4-documents/documents/custos_testing/get_users/get_02.png)

![Get Users - View Results](https://raw.githubusercontent.com/airavata-courses/orion/a4-documents/documents/custos_testing/get_users/get_03.png)



### Get Status

We requested the user status of 10 users with 10 seconds of ramp-up period. We were able to receive a 100% success rate.

![Get Status - Response](https://raw.githubusercontent.com/airavata-courses/orion/a4-documents/documents/custos_testing/get_status/status_01.png)

![Get Status - Summary Report](https://raw.githubusercontent.com/airavata-courses/orion/a4-documents/documents/custos_testing/get_status/status_02.png)

![Get Status - View Results](https://raw.githubusercontent.com/airavata-courses/orion/a4-documents/documents/custos_testing/get_status/status_03.png)




