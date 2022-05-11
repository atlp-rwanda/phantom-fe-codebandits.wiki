## Introduction
Axios is a great tool to send cross site as well same site requests to consume API. With a Frontend application, you bring your application to life through api calls. This project has its own [Backend API](https://github.com/atlp-rwanda/phantom-be-codebandits) built by the same team of contributors. How about testing...
I will not be diving much into testing, which is another topic. I will focus on mocking axios to ensure that you test all scenarios of your application with predefined data and error handling

## Content
> Getting started

> Jest setup

> Mocking setup

> Raise errors in return

> Returning specific responses

## Getting started
Assuming you already have the project setup, follow the following steps to setup the mock for axios. **Note**: Since axios allows you create a base instance that can be used across the whole application, setting up mocks require special attentions compared to global axios as you have to account for your **Instance** beside the axios global. This is the reason why `jest.mock('axios', get=>jest.fn())` fails some times. Check the footer for errors to look for and how to resolve them. Let's get this party started.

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
Since 