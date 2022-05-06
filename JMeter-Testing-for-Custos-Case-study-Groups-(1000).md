## JMeter testing for Custos Case Study - 10 Groups

### Mock data for testing

Generate Mock data from sources such as [Mockaroo](https://mockaroo.com). 

The User data we generated was as follows:
![Mockaroo User Data](https://raw.githubusercontent.com/airavata-courses/orion/a4-documents/documents/custos_testing/mockaroo_users.png)


### Add Groups

Before adding groups, we added users.
We sent 1000 requests to add groups with 5 seconds of ramp-up period. We were able to receive a 2.5% success rate. This is a consequence of the failures in adding users. The errors in adding users to the system contributed to the error in creation of groups.

![Add Groups - Response](https://raw.githubusercontent.com/airavata-courses/orion/a4-documents/documents/custos_testing/group_1000/add_01.png)

![Add Groups - Summary Report](https://raw.githubusercontent.com/airavata-courses/orion/a4-documents/documents/custos_testing/group_1000/add_02.png)

![Add Groups - View Results](https://raw.githubusercontent.com/airavata-courses/orion/a4-documents/documents/custos_testing/group_1000/add_03.png)

![Add Groups - View Graph Results](https://raw.githubusercontent.com/airavata-courses/orion/a4-documents/documents/custos_testing/group_1000/add_03.png)

We anticipated that the addition of groups would be successful in the 2.5% that the users were added. However, we received a 503 Error code, and a 100% error rate. 