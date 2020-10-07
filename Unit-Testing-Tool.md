## The Unit testing tool that has been used is "unittest".

I have written a test case that tests a view using the Django test client. The test client is a Python class that acts like a dummy web browser, allowing me to test my views and interact with my Django application the same way a user would. I will be able to access the test client by referring to self.client in my test methods. 

First, we will open the tests.py file.

Then we will add the following:

from django.test import TestCase 
class ViewsTestCase(TestCase):

    def test_index_loads_properly(self):
        """The index page loads properly"""
        response = self.client.get('127.0.0.1:8000')
        self.assertEqual(response.status_code, 200)
        # self.assertEqual(response.status_code, 404)

The ViewsTestCase contains a test_index_loads_properly method that uses the Django test client to visit the index/home page (Product list) of the website (http://127.0.0.1:8000, where it is the IP address of the server I am using). Then the test method checks whether the response has a status code of 200, which means the page responded without any errors. As a result, I can be sure that when the user visits, it will respond without errors too.

Here, we have created a test case for testing that the view rendering the index page works without errors.

I have also written test cases to test the behavior in urls.py file where we pass names. And also whether the correct template has been fetched.

class ViewPageTests(SimpleTestCase):

      def test_index_status_code(self):
           response = self.client.get('/')
           self.assertEquals(response.status_code, 200)

      def test_index_url_name(self):
           response = self.client.get(reverse('ShopHome'))
           self.assertEquals(response.status_code, 200)
      
      # Test case to test function of the urls.

      def test_correct_template(self):
           response = self.client.get(reverse('ShopHome'))
           self.assertEquals(response.status_code, 200)
           self.assertEquals(response, 'index.html')

      # Test case to test whether the correct template 'index.html' has been fetched.

#Unit testing for order(checkout)
    def test_read_order(self):
        self.assertEqual(self.order.order_id, self.order_id)
        self.assertEqual(self.order.items_jason, self.items_jason)
        self.assertEqual(self.order.amount, self.amount)
        self.assertEqual(self.order.email, self.email)
        self.assertEqual(self.order.address, self.address)
        self.assertEqual(self.order.city, self.city)
        self.assertEqual(self.order.state, self.state)
        self.assertEqual(self.order.zip_code, self.zip_code)
        self.assertEqual(self.order.phone, self.phone)
