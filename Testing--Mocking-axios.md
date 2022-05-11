## Introduction
Axios is a great tool to send cross site as well same site requests to consume API. With a Frontend application, you bring your application to life through api calls. This project has its own [Backend API](https://github.com/atlp-rwanda/phantom-be-codebandits) built by the same team of contributors. How about testing...
I will not be diving much into testing, which is another topic. I will focus on mocking axios to ensure that you test all scenarios of your application with predefined data and error handling

## Content
1. Getting started
2. Jest setup
3. Mocking setup
4. Raise errors in return
5. Returning specific responses
6. Error handling

## Getting started
Assuming you already have the project setup, follow the following steps to setup the mock for axios. **Note**: Since axios allows you create a base instance that can be used across the whole application, setting up mocks require special attentions compared to global axios as you have to account for your **Instance** beside the `axios` global. This is the reason why `jest.mock('axios', get=>jest.fn())` fails some times. Check the footer for errors to look for and how to resolve them. Let's get this party started.

### Jest configurations
Assuming you already have the entry file for your jest test.
1. Create a folder and name it `__mock__` at the root of your project. **Where you have the package.json file**
2. Inside the folder create a file called `axios.js`
> This is where the actual mocking take place
3. Put the following lines of code into the file and save it
```js
const mockAxios = jest.genMockFromModule('axios');

// This is the key to fix the axios.create() undefined error!
// The error I was talking about
mockAxios.create = jest.fn(() => mockAxios);
export default mockAxios;
```
> We creating a file, if you run your tests now, you will see that the axios will now be testing since it is executed. Lookout for some gotcha you moments. 

### Attention
Since we are mocking globally axios, the execution will take place **synchronously** which will affect the components that rely on backend data being return as an **array[]**. To address such issue, we have to define the global scope for `.get` method of `axios` to always return a list of data as an array. Note that this will be overridden with your custom mock response. All we do is add this line to `__mock__/axios.js` file before exporting

```js
mockAxios.get = jest.fn(() => Promise.resolve({ data: { data: [] } }));
```
After that you can be assured that your tests will pass.
At the end we should have these lines into the file
```
const mockAxios = jest.genMockFromModule('axios');

// this is the key to fix the axios.create() undefined error!
mockAxios.create = jest.fn(() => mockAxios);
mockAxios.get = jest.fn(() => Promise.resolve({ data: { data: [] } }));
export default mockAxios;
```

### Custom return for specific test
You can customize the value to be returned on specific test inside the `it` call or using the `beforeEach` to affect the whole testSuite. We are looking at three scenarios and where we applied that in our app. On each file where you want to customize the return value. You have to import the actual axios. To differentiate that since `axios` has a default export, we are importing like this
```js
import mockAxios from "axios"
```

#### Inside the `it` call
Testing errors `Requests with status code above 400`
```js
mockAxios.post.mockImplementationOnce(() => {
      return Promise.reject({
        status: 400,
        data: { data: { message: 'Email not found' } }
      });
    });
```
Testing success
```js
    mockAxios.post.mockImplementationOnce(() => {
      return Promise.resolve({
        status: 200,
        data: { data: { message: 'Link is sent' } }
      });
    });
```

### Handling errors (Gotcha you moments)
> To be added as we solve those
