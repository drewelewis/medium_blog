# Simplified Automated QA Testing on Azure DevOps

**Author:** Drew Lewis
**Date:** May 6, 2020
**Tags:** Selenium Test Automation, Azure DevOps, Quality Assurance

---

In this post, I will walk you through an approach to getting started with Automated QA Testing on Azure DevOps. We will be using free open source tools for this and will primarily rely on Selenium, Selenium IDE, and Azure DevOps. This approach will minimize the need for complex tools, but an ability to understand JavaScript will be helpful. I chose JavaScript as the language of choice as most teams regardless of what they write on the server-side, have experience with JavaScript. So whether you're a C#, Python, or Java Developer, you are probably running some JavaScript on the client-side, so this will benefit a larger group of people.

In working with a broad range of organizations that have embraced a DevOps culture, many still rely on manual testing processes. The more mature organizations have automated build and release pipelines, some automated unit tests, and static code analysis. This is understandable though as most teams look at automation from the developer lens and focus very little on improving the Quality Assurance processes. Obviously, not all do, but in short, developers are building automation, and focus on automating the application development processes that benefit the actual development of the software and not the testing side of things.

Setting up automated testing can be complex, but I wanted to build out an automated testing system that would be simple to understand and implement, yet cover most of the basic needs of test automation. You shouldn't have to be a full-time developer or engineer to set up something that can benefit your team. The approach I take doesn't rely on VM creation and management and steers clearly away from Docker containers. Those approaches are good if you wanted to set up a robust Selenium Grid, but can be pretty complex once you dig into them a bit. Those solutions will get you the most testing throughput, but can best be left for teams that are doing many large intra-day deployments and tests.

---

## So Why Automated Testing?

If you are reading this article you most likely understand the value of automated testing, but it makes sense to understand why we are going through the trouble of taking our manual testing duties and automating them.

Test automation is superior in almost every way but in general, here is what comes to mind.

- Automated tests execute fast
- Automated tests are repeatable
- Automated tests can run continuously

---

## Getting Started

For this approach, I will be using the following tools but will walk you through the basics of how each is used.

**Azure DevOps** — our code repository, execution, reporting, and scheduling platform.

**Visual Studio Code** — a cross-platform editor we will use to edit and modify our scripts. [https://code.visualstudio.com/download](https://code.visualstudio.com/download)

**Firefox Browser** — the web browser that will be used with our automation. [https://www.mozilla.org/en-US/exp/firefox/new/](https://www.mozilla.org/en-US/exp/firefox/new/). We have a choice of the most common browsers, but Firefox is what I chose.

**Selenium** — our end to end testing platform, installed as an NPM package. For more information, please visit [https://www.selenium.dev/](https://www.selenium.dev/)

**Selenium IDE** — a browser plugin that will allow us to record user activity and generate scripts. [https://www.selenium.dev/selenium-ide/](https://www.selenium.dev/selenium-ide/)

**Node.js** — the runtime that we will use to execute our test script. [https://nodejs.org/en/](https://nodejs.org/en/)

**Mocha** — our test execution framework, installed as an NPM package. For more information, please visit [https://mochajs.org/](https://mochajs.org/)

**Gecko Driver** — the plugin required by Selenium to drive Firefox remotely. [https://github.com/mozilla/geckodriver/releases](https://github.com/mozilla/geckodriver/releases)

---

## Our Scenario

For this approach, I will be testing a typical e-commerce site.

ContosoOutdoors is a fictitious online camping equipment retailer that I will use for our purposes.

## What to test

For an e-commerce site, you definitely would want to test the following scenarios at a minimum.

- Finding products to purchase
- Adding products to a shopping cart
- Paying for an order

These scenarios are quite nuanced and would just be a good start, but generally, you will want a lot more tests. For this demo, the number of tests are not as important as showing you how to wire everything together. You will be able to add on to what we build very quickly to define a full suite of tests.

---

## Our Code Editor

To get started, the first thing you will want to do is install Visual Studio Code. [https://code.visualstudio.com/download](https://code.visualstudio.com/download). Any editor will do but the simple connection to Azure DevOps and syntax highlighting makes this a good choice.

---

## Our Browser

For this demo I used Firefox. In addition to installing Firefox, you have to install the Gecko Driver. Installing Firefox should be straight forward, but the Gecko Driver is an exe that has to be downloaded and added to your PATH variables. For my demo, I just downloaded the Gecko Driver and saved it into my `C:/windows/system32` directory.

---

## Setting up Azure DevOps

Next, we will need an Azure DevOps project. The Azure DevOps project will house both our execution pipelines and a code repository that will be used to store our scripts. For this, I have created a new Azure DevOps project named ContosoOutdoors for demonstration purposes.

To get a new repository created, I followed the following documentation: [https://docs.microsoft.com/en-us/azure/devops/repos/git/create-new-repo?view=azure-devops](https://docs.microsoft.com/en-us/azure/devops/repos/git/create-new-repo?view=azure-devops)

One important thing to note: When you are creating your new repository, be sure to choose the **Node** option in the `.gitignore` dropdown. Since we will be using Node as our scripting language, this choice will ensure only the correct items in our code get committed to our repository.

For more info on `.gitignore`, check out the following: [https://git-scm.com/docs/gitignore](https://git-scm.com/docs/gitignore).

When I was creating the repository I had a repository named ContosoOutdoors and another repository named ContosoOutdoorsAutomation as follows. ContosoOutdoors is the name of the default repository that gets created, and the ContosoOutdoorsAutomation repository will house the test automation scripts.

---

## Cloning our Repository

Once I had my repository set, the next step was to clone this to my computer. From the dropdown list, I selected ContosoOutdoorsAutomation, and then selected the **Clone in VS Code** option. This step will essentially map the filesystem on your computer to your remote repository in Azure DevOps.

For the next step you will be prompted for a location on your computer, and for this I had an existing folder at `C://projects` that I selected using the **Select Repository Location** button. Once selected, Visual Studio Code will open.

After a few moments, Visual Studio Code will download the code from your repository and prompt you to open. Select the **Open** button.

---

## Visual Studio Code Azure DevOps Extension

The next step we will install the Azure DevOps extension in Visual Studio Code. In Visual Studio Code, under the menu item **View**, choose **Extensions**.

You will then see a Search Extensions in Marketplace textbox. Type in **Azure Repos**, and select the green **Install** button.

The Azure Repos Extension will install in the background, and now you can head back to our code by selecting the Explorer button or by typing `Ctrl-Shift-E`.

### Testing our Azure Repos Extension

To test that Visual Studio Code is configured properly, let's make a small change to our `readme.md` file. Find the following line and give the readme file a more meaningful description and save.

Next on your keyboard select `F1` and type `Git: Commit` and hit enter. You will then enter a message which is a brief explanation of what you are trying to commit. For this, I entered "Changed the text in the readme.md file."

Now we will push our changes back to our Azure DevOps repository. On your keyboard select `F1` again and type `Git: Push` and hit enter.

To verify, head back to our repository in Azure DevOps Services, and you should see your changes.

---

## Setting Up Our Scripts

Now that we have our Azure DevOps Services configured and verified, the next step is to modify our code to run Selenium. For this part, we will need to ensure we have Node.js installed. To install Node.js, please visit [https://nodejs.org/en/](https://nodejs.org/en/) and download the latest copy for your operating system.

Once Node.js is installed, let's go back to Visual Studio Code and in the top menu choose **Terminal**, then **New Terminal**.

In the terminal window which will most likely be at the bottom of your screen type `npm init`. When prompted choose all the defaults by hitting Enter, but when asked for the entry point type `test.js`. You should see something similar to below.

```
C:\Projects\ContosoOutdoorsAutomation>npm init
This utility will walk you through creating a package.json file.
It only covers the most common items, and tries to guess sensible defaults.

See `npm help json` for definitive documentation on these fields
and exactly what they do.

Use `npm install <pkg>` afterwards to install a package and
save it as a dependency in the package.json file.

Press ^C at any time to quit.
package name: (contosooutdoorsautomation)
version: (1.0.0)
description:
entry point: (index.js) test.js
test command: test
git repository: (your repo location should appear here)
keywords:
author:
license: (ISC)
About to write to C:\Projects\ContosoOutdoorsAutomation\package.json:

{
  "name": "contosooutdoorsautomation",
  "version": "1.0.0",
  "description": "ContosoOutdoors Test Automation is a suite of the QA processes of ContosoOutdoors.",
  "main": "test.js",
  "scripts": {
    "test": "test"
  },
  "repository": {
    "type": "git",
    "url": "(your repo location should appear here)"
  },
  "author": "",
  "license": "ISC"
}
```

Next, we will need to install a couple of dependencies, so back in the terminal, enter the following commands.

```
npm install --global mocha
npm install selenium-webdriver
```

Once those commands finish we will have everything we need from a code dependency perspective complete.

---

## Recording Our Automated Tests

### Selenium IDE

Even though this is a simplified approach, there is no getting around the fact that Selenium will need a script to execute in order to control our browser and assert our tests. We will need a script for each test suite, but will for the most part not hand-code them.

To generate our Selenium scripts, we will use a Selenium IDE browser extension to record our test. We will start a recording, spin through our website, make some assertions, and then save our test. Once a test is saved, we can export it as a script file that we will add to our solution. This will form the basis of how we get a working script, but at some point in the future, you will want to tweak your scripts to execute more efficiently.

Selenium IDE can be downloaded from here: [https://www.selenium.dev/selenium-ide/](https://www.selenium.dev/selenium-ide/)

I won't go into further detail on using the Selenium IDE, but you can follow the documentation here to get things set up and run a test: [https://www.selenium.dev/selenium-ide/docs/en/introduction/getting-started](https://www.selenium.dev/selenium-ide/docs/en/introduction/getting-started)

### Saving and Exporting our Test Script

Once I was done recording my script, the next task was to save the script and export it to our project in Visual Studio Code.

You can see from the screenshot below I have a scenario where I search for a product from our ContosoOutdoors e-commerce site. As is, we won't be able to run this in Azure DevOps so we will export this as JavaScript. From the ellipses, next to our test scenario, choose **Export**.

On the modal that appears next, please make the following choices and then select the **EXPORT** button. Please be sure to select **JavaScript Mocha** as the language, and uncheck all the boxes.

When prompted, save your file as `test.js`, within our project.

### Back to Visual Studio Code

Back in Visual Studio Code, you will now see something similar to the following. You can see we now have our `test.js` file. If you want to test your work you can scroll down to the terminal window and type `mocha` and hit enter. If all is well you will see a Firefox browser open up and run through your test.

By looking at my code you can see that I navigated to the homepage of ContosoOutdoors, searched for boots, and added them to my cart. I have commented the code so you can see what parts of the Selenium script are responsible for each step. Of course, you can leave the code as is or you can make modifications as needed to execute your tests perfectly. To fine-tune your script, please have a look at the Selenium IDE documentation for suggestions.

**Important:** one additional item has to be updated. Open your `package.json` file, and in the scripts section, change the test value as below. This change will tell our script to save all output to a file called `result.xml` which we will use later. Mocha is able to run our test and also export it to common test result formats.

```
npx mocha --reporter xunit > result.xml
```

If you are satisfied with your script, you can now do another commit and push to Azure DevOps.

---

## Azure DevOps Pipelines

Our final step in automating our Selenium testing is to configure a Build and a Release pipeline in Azure DevOps.

### Build Pipeline

Our build pipeline will be used to pull our code from the source code repository and package into an artifact that we can execute.

### Release Pipeline

Our release pipeline will be used to pull our built artifact, execute our Selenium test, and then publish our execution report.

### Define the Build Pipeline

To start, we will first begin with our build pipeline.

On the left hand side menu in Azure DevOps, hover over the Pipelines icon, and select **Pipelines**, and on the resulting page choose **Create Pipeline**.

In the new pipeline screen, select **Use the Classic Editor**.

On the Select a Source screen, be sure to select the **ContosoOutdoorsAutomation** repository and choose the **Continue** button.

On the choose a template screen I selected **Start with an Empty Job**.

On the resulting page, the first thing you want to do is choose a **Microsoft hosted agent** and **Ubuntu 16.04** as the Agent Specification.

Next we will add a few tasks to our pipeline. Tasks are just blocks of execution that you can use to build your code.

For my first task, I have added **npm install**. Npm install will take our code, and ensure that all the local packages needed are downloaded into our project. For our purposes, when this runs, the Selenium Webdriver dependency is downloaded.

Next, we copy our project files to a staging directory using the **Copy Files** task. Since we are using Microsoft hosted agents, this is a directory that is within Azure DevOps and we don't need to worry too much about it. It is important to get the configurations correct. The Source Folder and Target Folder values are very important.

The final task that was added was a **Publish Build Artifacts** task.

Finally, we can hit the **Save and Queue** menu item. On the resulting screen, you will see that your code is building. You can click around and see the status of each step of your build pipeline. If all was successful, you will see an indicator that you have built your code, and will also see that you have 1 item published.

### Define the Release Pipeline

The release pipeline for our project will act as our Selenium test runner. On our local machine, we needed to install many dependencies (see above) to execute a Selenium test. Thankfully all of those dependencies have been installed on the agent that is running on Azure DevOps. The Azure DevOps team maintains the hosted agents and have included the most common software dependencies needed by most automated pipelines.

Note: to see all the installed items on an Azure DevOps Microsoft-hosted agent you can have a look at the following list of Agents and included software: [https://docs.microsoft.com/en-us/azure/devops/pipelines/agents/hosted?view=azure-devops#use-a-microsoft-hosted-agent](https://docs.microsoft.com/en-us/azure/devops/pipelines/agents/hosted?view=azure-devops#use-a-microsoft-hosted-agent)

Much like our build pipeline, we will start with an empty template. To begin, on the left-hand menu of Azure DevOps choose **Releases**.

On the next screen, the first thing you will do is point to your artifact from your build pipeline. You will configure these values based on what you named your build pipeline.

On the Add an artifact setting, choose **Build** as your Source type, and for the rest of the settings will point to your build pipeline settings, then select the **Add** button.

Like in our build pipeline, we will add new tasks to execute our tests. The build pipeline just packages our code for execution, but the release pipeline will execute our Selenium scripts.

Like our build pipeline the first task we will add is **NPM**. Remember in our build pipeline definition, we used the `npm install` command, in our release pipeline we will use the `npm test` command. To make this change, we will select **custom** as the Command option since `npm test` is not a built-in option.

Next, under Commands and arguments, enter `test`. Next be sure to check the **Continue on error** setting as we don't want our Selenium test to halt if it finds an error.

One thing to note: Mocha will take our test result and save it as an XUnit format, but in the **Publish Test Results** task, for this to work you need to select **JUnit** as the test result format. The task supports XUnit but in my testing, will not publish the result, so select JUnit for now. I suspect there might be a bug in Mocha or the Publish Test Results task.

Now we can save our pipeline and choose the **Create Release** button to kick off our Selenium test.

Once our release is finished you can see the results. In the highlighted area you can see that we have one error and a 50% pass rate. Click on that area to see the details.

Below you can see the details of our Selenium test. We had just 2 tests in our setup, but I went ahead and added a few more to make things more interesting. You can see we now have 10 test cases, their names, execution time, and the result of each test. These results are stored on the Azure DevOps Service so you don't have to worry about saving them locally.

---

## Next Steps

To extend this even further and enjoy the benefits of our work, we can now schedule this test automation to run many times per day, overnight or on-demand. We are no longer at the mercy of staffing requirements, skill level, or team member availability to execute these important tests.

Once this is set up, the most daunting task remaining is to keep your tests in sync with your application changes. For the best approach there, limit the use of Selenium code that looks at the UI layer from a styling perspective, but point your selectors to data attributes instead of class names or style attributes.

Over time, your UI will change from a look and feel perspective, so aligning your tests to css selectors like `button[data-ui='btn-continue-shopping']` will limit your rework significantly.

As always, send me over any questions and let me know what you think.
