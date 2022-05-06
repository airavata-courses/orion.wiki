## JMeter testing for Custos Case Study - 10 Groups

### Mock data for testing

Generate Mock data from sources such as [Mockaroo](https://mockaroo.com). 

The User data we generated was as follows:
![Mockaroo User Data](https://raw.githubusercontent.com/airavata-courses/orion/a4-documents/documents/custos_testing/mockaroo_users.png)


### Add Groups

Before adding groups, we added users.
We sent 10 requests to add groups with 10 different users with 10 seconds of ramp-up period. We were able to receive a 100% success rate.

![Add Groups - Response](https://raw.githubusercontent.com/airavata-courses/orion/a4-documents/documents/custos_testing/add_group/add_01.png)

![Add Groups - Summary Report](https://raw.githubusercontent.com/airavata-courses/orion/a4-documents/documents/custos_testing/add_group/add_02.png)

![Add Groups - View Results](https://raw.githubusercontent.com/airavata-courses/orion/a4-documents/documents/custos_testing/add_group/add_03.png)


### Update Groups

We sent 10 requests to update groups with 10 different `group_id`s with 10 seconds of ramp-up period. We were able to receive a 100% success rate.

![Update Groups - Response](https://raw.githubusercontent.com/airavata-courses/orion/a4-documents/documents/custos_testing/update_group/update_01.png)

![Update Groups - Summary Report](https://raw.githubusercontent.com/airavata-courses/orion/a4-documents/documents/custos_testing/update_group/update_02.png)

![Update Groups - View Results](https://raw.githubusercontent.com/airavata-courses/orion/a4-documents/documents/custos_testing/update_group/update_03.png)



### Get All Groups

We sent a request to get all Groups and were able to retrieve all the groups.


![Get Groups - Response](https://raw.githubusercontent.com/airavata-courses/orion/a4-documents/documents/custos_testing/get_groups/get_01.png)

![Get Groups - Summary Report](https://raw.githubusercontent.com/airavata-courses/orion/a4-documents/documents/custos_testing/get_groups/get_02.png)

![Get Groups - View Results](https://raw.githubusercontent.com/airavata-courses/orion/a4-documents/documents/custos_testing/get_groups/get_03.png)


