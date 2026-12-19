# Locators in Selenium

- We can identify various elements on the web using **Locators**.
- Locators are addresses that identify a web element uniquely within the page.

## Types of Locators

```text
                         Locators
                            |
          +-----------------+------------------+
          |                                    |
     Basic Locators                    Customized Locators
          |                                    |
     +----+-----+                         +----+---------------------+
     |    |     |                         |        						 |
     ID  Name  LinkText              CSS Selector  						XPath
                |                         |        						 |
          PartialLinkText            +----+------+ 						 +------------+
                                     |         	|						 |            |
                                Tag+ID  Tag+Class 					Absolute    Relative
                                        Tag+Attribute 					XPath    XPath
                                        Tag+Class+ Attribute
     
     Other Basic Locators:
     - Class Name
     - TagName
```

### 1. Basic Locators
- ID
- Name
- LinkText
- PartialLinkText
- Class Name
- TagName

Example-

```java

import java.util.List;
import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;

public class Locators {

    public static void main(String[] args) {

        WebDriver driver = new ChromeDriver();

        driver.get("https://demo.opencart.com/");
        driver.manage().window().maximize();

        // 1. ID
        driver.findElement(By.id("logo")).isDisplayed();

        // 2. Name
        driver.findElement(By.name("search")).sendKeys("ice");

        // 3. LinkText
        driver.findElement(By.linkText("Tablet"));

        // 4. PartialLinkText
        driver.findElement(By.partialLinkText("Tabl"));

        // 5. ClassName
        driver.findElement(By.className("class-name"));

        // 6. TagName
        driver.findElement(By.tagName("input"));

        // findElements() using ClassName
        List<WebElement> headerlinks =
                driver.findElements(By.className("list-inline-item"));

        System.out.println("Total Number of HeaderLinks = "
                + headerlinks.size());

    }
}
```

#### findElement() and findElements()

| findElement() | findElements() |
|---|---|
| Returns a single WebElement. | Returns a List of WebElements. |
| Returns the first matching element. | Returns all matching elements. |
| Throws NoSuchElementException if no match is found. | Returns an empty list if no match is found. |

##### Three Scenarios

**Scenario 1: Locator matches a single element**
- `findElement()` → Single WebElement
- `findElements()` → List containing one WebElement

**Scenario 2: Locator matches multiple elements**
- `findElement()` → First matching WebElement
- `findElements()` → All matching WebElements

**Scenario 3: Locator does not match any element**
- `findElement()` → NoSuchElementException
- `findElements()` → Empty List (0 elements)


### 2. Customized Locators

**A. CSS Selector**
- Tag and ID
- Tag and Class
- Tag and Attribute
- Tag, Class and Attribute

**B. XPath**
- Absolute XPath
- Relative XPath

####  
# Customized Locators in Selenium

## 1. CSS Selector

CSS Selector is a customized locator used to identify web elements using HTML tags, IDs, classes, and attributes.

### Types of CSS Selectors

**1. Tag and ID**
- Syntax: `tagname#idvalue`
- Example:
```java
driver.findElement(By.cssSelector("input#username"));
```

**2. Tag and Class**
- Syntax: `tagname.classname`
- Example:
```java
driver.findElement(By.cssSelector("input.form-control"));
```

**3. Tag and Attribute**
- Syntax: `tagname[attribute='value']`
- Example:
```java
driver.findElement(By.cssSelector("input[name='email']"));
```

**4. Tag, Class and Attribute**
- Syntax: `tagname.classname[attribute='value']`
- Example:
```java
driver.findElement(By.cssSelector("input.form-control[name='email']"));
```

| Locator | Syntax | Example |
|---|---|---|
| CSS Tag + ID | `tag#id` | `input#username` |
| CSS Tag + Class | `tag.class` | `input.form-control` |
| CSS Tag + Attribute | `tag[attr='value']` | `input[name='email']` |
| CSS Tag + Class + Attribute | `tag.class[attr='value']` | `input.form-control[name='email']` |

## 2. XPath

XPath stands for XML Path Language. It is used to navigate through HTML documents and identify web elements using their attributes and DOM structure.

### Types of XPath

**1. Absolute XPath**
- Starts from the root node of the HTML document.
- Uses a single slash (`/`).
- Represents the complete path to the target element.
- More fragile because changes in HTML structure can break it.
- Does not use any attributes.
- traverse through each node till it finds element
- 

Example:
```java
driver.findElement(By.xpath("/html/body/div/div/input"));
```

**2. Relative XPath**
- Can locate an element from anywhere in the HTML document.
- Starts with a double slash (`//`).
- Uses tags, attributes, and conditions to identify elements.
- Generally preferred because it is more flexible.
- Works with Attributes.
- directly jump and find the elements


Example:

```java
driver.findElement(By.xpath("//input[@id='username']"));

// 1. XPath with Single Attribute
// Use when one attribute is sufficient to identify an element.
driver.findElement(By.xpath("//input[@id='username']"));


// 2. XPath with Multiple Attributes
// Use when one attribute is not sufficient to identify an element.
// Matches the element using multiple attribute conditions.
driver.findElement(By.xpath("//input[@id='username'][@name='user']"));


// 3. XPath with AND Operator
// Use when both conditions must be satisfied.
// Returns elements matching both conditions.
driver.findElement(By.xpath("//input[@id='username' and @name='user']"));


// 4. XPath with OR Operator
// Use when either one of the conditions is sufficient.
// Returns elements matching at least one condition.
driver.findElement(By.xpath("//input[@id='username' or @name='user']"));


// 5. XPath with Inner Text (text())
// Use when an element needs to be identified using its exact text.
// Matches the element containing the specified text.
driver.findElement(By.xpath("//a[text()='Desktops']"));


// 6. XPath with contains()
// Use when the complete attribute value or text is not known.
// Matches elements containing the specified partial value.
driver.findElement(By.xpath("//input[contains(@id,'user')]"));


// 7. XPath with starts-with()
// Use when the starting part of an attribute value is fixed.
// Matches elements whose attribute value starts with the given text.
driver.findElement(By.xpath("//input[starts-with(@id,'user')]"));


// 8. Handling Dynamic Attributes

// Using Multiple Attributes
// Use when some attributes remain constant even if others change.
driver.findElement(By.xpath("//*[@id='username' and @name='user']"));

// Using contains()
// Use when part of the dynamic attribute value remains constant.
driver.findElement(By.xpath("//*[contains(@id,'user')]"));

// Using starts-with()
// Use when the starting characters of a dynamic attribute remain constant.
driver.findElement(By.xpath("//*[starts-with(@id,'user')]"));

// Using contains() with Text
// Use when the complete text is dynamic or partially known.
driver.findElement(By.xpath("//*[contains(text(),'Desktop')]"));


// 9. Chained XPath
// Use when an element is identified through its parent-child hierarchy.
// Navigates through the HTML structure to reach the target element.
driver.findElement(By.xpath("//div[@id='XYZ']/a/img"));
```



### XPath Axes in Selenium


```java
// 1. Parent
// Selects the immediate parent of the current element.
// Use when you know the child element and want to locate its parent.
driver.findElement(By.xpath("//input[@id='username']/parent::div"));


// 2. Child
// Selects only the direct child elements of the current element.
// Use when you want to locate elements directly inside a parent.
driver.findElement(By.xpath("//div[@id='user-details']/child::input"));


// 3. Ancestor
// Selects all parent, grandparent and higher-level elements.
// Use when you want to navigate upwards through the DOM hierarchy.
driver.findElement(By.xpath("//input[@id='username']/ancestor::div"));


// 4. Descendant
// Selects all child elements at any depth.
// Use when you want to locate elements inside a parent, including nested elements.
driver.findElement(By.xpath("//div[@id='user-details']/descendant::input"));


// 5. Following-Sibling
// Selects all sibling elements appearing after the current element.
// Use when you want to locate an element positioned after another element at the same level.
driver.findElement(By.xpath("//label[text()='Username']/following-sibling::input"));

driver.findElement(By.xpath("//label[text()='Username']/following-sibling::*"));


// 6. Preceding-Sibling
// Selects all sibling elements appearing before the current element.
// Use when you want to locate an element positioned before another element at the same level.
driver.findElement(By.xpath("//input[@id='password']/preceding-sibling::label"));

driver.findElement(By.xpath("//input[@id='password']/preceding-sibling::*"));


// 7. Following
// Selects elements appearing after the current element in document order.
// Excludes descendants.
// Use when the target element is located later in the HTML structure.
driver.findElement(By.xpath("//label[text()='Username']/following::button"));

driver.findElement(By.xpath("//label[text()='Username']/following::*"));


// 8. Preceding
// Selects elements appearing before the current element in document order.
// Excludes ancestors.
// Use when the target element is located earlier in the HTML structure.
driver.findElement(By.xpath("//button[text()='Login']/preceding::input"));

driver.findElement(By.xpath("//button[text()='Login']/preceding::*"));


// 9. Self
// Selects the current element itself.
// Use when you want to refer to the same element.
driver.findElement(By.xpath("//input[@id='username']/self::input"));


// 10. Ancestor-or-Self
// Selects the current element and all its ancestors.
// Use when you want the current element along with its parent hierarchy.
driver.findElement(By.xpath("//input[@id='username']/ancestor-or-self::*"));


// 11. Descendant-or-Self
// Selects the current element and all its descendants.
// Use when you want the current element along with all elements inside it.
driver.findElement(By.xpath("//div[@id='user-details']/descendant-or-self::*"));

```

| Absolute XPath | `/` | `/html/body/div/input` |
| Relative XPath | `//` | `//input[@id='username']` |

	

# Selenium WebDriver Methods

- [Get Methods](#get-methods)
- [Conditional Methods](#conditional-methods)
- [Browser Methods](#browser-methods)
- [Wait Methods](#wait-methods)
  - [Sleep](#sleep)
  - [Implicit Wait](#implicit-wait)
  - [Explicit Wait](#explicit-wait)
  - [Fluent Wait](#fluent-wait)
- [Navigation Methods](#navigational-methods)

---

## Get Methods

Get methods are accessed through the **WebDriver instance**. They work on **web pages**, not on web elements.

| Method 						| Description 				|
|-------------------------------|---------------------------|
| `get("URL")` 				| Opens the URL in the browser. |
| `getTitle()` 				| Returns the title of the page. |
| `getCurrentUrl()` 			| Returns the URL of the page. |
| `getPageSource()` 			| Returns the source code of the page. |
| `getWindowHandle()` 		| Returns the ID of the single browser window. |
| `getWindowHandles()` 		| Returns the IDs of multiple browser windows. |

```java
WebDriver driver = new ChromeDriver();

// get("URL") -- opens the URL in the browser
driver.get("https://opensource-demo.orangehrmlive.com/web/index.php/auth/login");
driver.manage().timeouts().implicitlyWait(Duration.ofSeconds(60));

// getTitle() -- returns the title of the page
System.out.println(driver.getTitle());

// getCurrentUrl() -- returns the URL of the page
System.out.println(driver.getCurrentUrl());

// getPageSource() -- returns the source code of the page
System.out.println(driver.getPageSource());

// getWindowHandle() -- returns the ID of the single browser window
String windowId = driver.getWindowHandle();   // e.g. CAA2B958EA718D3F55228AEBECD4819C (different every time)
System.out.println(windowId);

// getWindowHandles() -- returns the IDs of multiple browser windows
driver.findElement(By.linkText("OrangeHRM, Inc")).click();

Set<String> windowIds = driver.getWindowHandles();
System.out.println(windowIds);   // e.g. [50603C56C4256654946315CE994C9643, FFC235AB453C0302824F4927A1BFE441]
```

---

## Conditional Methods

Conditional methods are accessed through a **web element** and return a **`true` / `false`** value.

| Method 					| Description 	|
|---------------------------|-----------------|
| `isDisplayed()` 		| Checks the displayed status of the element. |
| `isEnabled()` 			| Checks whether the element is enabled or disabled. |
| `isSelected()`			| Checks whether the element is selected or not, e.g. radio buttons, checkboxes, dropdowns. |

**isDisplayed()**

```java
WebDriver driver = new ChromeDriver();
driver.get("https://kalyanifoods.co/");

driver.manage().timeouts().implicitlyWait(Duration.ofSeconds(10));
boolean logo = driver.findElement(By.xpath("//img[@alt='Kalyani Foods Logo']")).isDisplayed();
System.out.println("Logo is displayed: " + logo);
```

**isEnabled()**

```java
WebElement search = driver.findElement(By.xpath("//input[@placeholder='Search products...']"));
boolean status = search.isEnabled();
System.out.println("Search box is enabled: " + status);
```

**isSelected()**

```java
driver.get("https://demoqa.com/radio-button");

WebElement yes = driver.findElement(By.xpath("(//input[@name='like'])[1]"));
WebElement impressive = driver.findElement(By.xpath("(//input[@name='like'])[2]"));

System.out.println("Before selecting............");
System.out.println(yes.isSelected());
System.out.println(impressive.isSelected());

System.out.println("After selecting Yes..............");
yes.click();
System.out.println(yes.isSelected());
System.out.println(impressive.isSelected());
```

---

## Browser Methods

| Method 			| Description |
|-------------------|-------------|
| `close()` 		| Closes the currently focused browser window (tab). |
| `quit()` 		| Closes all the browser windows and ends the session. |

---

## Wait Methods

### Sleep

`Thread.sleep()` is a Java method that pauses the execution of the script for a fixed time, whether or not the element is ready. The script always waits for the full duration, even if the element appears earlier. If the time is too short, the script fails; if it is too long, execution is slowed down.


| Advantages | Disadvantages |
|------------|---------------|
| Easy to use. | If the time mentioned is not sufficient to load the web page, an exception occurs. |
| | It always waits for the maximum time, which reduces the performance of the script. |
| | It needs to be used multiple times. |

### Implicit Wait
Implicit wait is global and applies to element lookup.
Implicit wait is set once for the driver and applies to every `findElement()` call in the script. If the element is not found immediately, Selenium keeps checking the DOM until the element appears or the timeout ends. If the element appears earlier, it moves on without waiting for the full time. If the element is still not found after the timeout, it throws `NoSuchElementException`.

```java
driver.manage().timeouts().implicitlyWait(Duration.ofSeconds(10));
```

| Advantages | Disadvantages |
|------------|---------------|
| Written once, as a single statement. | If the time is not sufficient, an exception occurs. |
| Does not wait for the maximum time if the element is available. | |
| Applicable for elements. | |

### Explicit Wait

Explicit wait is applied to a specific element and waits for a particular condition, such as visibility or clickability. `WebDriverWait` checks the condition repeatedly (every 500 ms by default) until it becomes true or the timeout expires. If the timeout expires, it throws `TimeoutException`. It is more flexible than implicit wait because each element can have its own condition and timeout.


| Condition | Purpose |
|-----------|---------|
| `visibilityOf()` | Waits until an existing WebElement becomes visible. |
| `visibilityOfElementLocated()` | Waits until the element found by the locator becomes visible. |
| `presenceOfAllElementsLocatedBy()` | Waits until all matching elements are present in the DOM. |
| `visibilityOfAllElementsLocatedBy()` | Waits until all matching elements are visible. |
| `visibilityOfAnyElementsLocatedBy()` | Waits until at least one matching element is visible. |
| `numberOfElementsToBe()` | Waits until the number of matching elements equals the expected count. |
| `stalenessOf()` | Waits until an element is detached from the DOM. |
| `attributeToBe()` | Waits until an element's attribute has the expected value. |
| `textToBePresentInElement()` | Waits until specific text appears in an existing WebElement. |
| `invisibilityOf()` | Waits until a WebElement becomes invisible or stale. |
| `urlContains()` | Waits until the URL contains the specified text. |
| `urlToBe()` | Waits until the URL matches the expected URL. |

```java
WebDriver driver = new ChromeDriver();
WebDriverWait myWait = new WebDriverWait(driver, Duration.ofSeconds(10));   // declaration
driver.get("URL");
driver.manage().window().maximize();

WebElement txtUsername = myWait.until(ExpectedConditions.visibilityOfElementLocated(By.xpath("xpath")));

txtUsername.sendKeys("Username");
```

### Fluent Wait

Fluent wait is an advanced form of explicit wait in which we configure the maximum timeout, the polling interval, and the exceptions to ignore. Selenium checks the condition at every polling interval and ignores the specified exceptions, such as `NoSuchElementException`, until the condition is met or the timeout expires. If the timeout expires, it throws `TimeoutException`.

```java
WebDriver driver = new ChromeDriver();

Wait<WebDriver> wait = new FluentWait<WebDriver>(driver)   // declaration
        .withTimeout(Duration.ofSeconds(30))               // maximum time to wait for a condition
        .pollingEvery(Duration.ofSeconds(5))               // time interval between checking the condition
        .ignoring(NoSuchElementException.class);           // ignores specified exceptions during waiting

WebElement element = wait.until(d ->                       // waits until the given condition becomes true
        d.findElement(By.name("q"))
);

element.sendKeys("Selenium Java");
```

| Method | Purpose |
|--------|---------|
| `withTimeout()` | Maximum time to wait for a condition. |
| `pollingEvery()` | Time interval between checking the condition. |
| `ignoring()` | Ignores specified exceptions during waiting. |
| `until()` | Waits until the given condition becomes true. |




## Navigational Methods

Navigation commands are used to navigate between web pages, such as opening a URL, going back, going forward, and refreshing a page. Selenium provides them through the `navigate()` method.

| Command | Description |
|---------|-------------|
| `navigate().to()` | Opens a specified URL. |
| `navigate().back()` | Navigates to the previous page. |
| `navigate().forward()` | Navigates to the next page. |
| `navigate().refresh()` | Refreshes the current webpage. |

**navigate().to()**: opens a specific URL.


```java
driver.navigate().to("https://www.google.com");
```

**navigate().back()**: navigates to the previous page.

```java
driver.navigate().back();
```

**navigate().forward()**: navigates to the next page.

```java
driver.navigate().forward();
```

**navigate().refresh()**: refreshes the current webpage.

```java
driver.navigate().refresh();
```

###  Example

```java
public class NavigationCommands {

    public static void main(String[] args) {

        WebDriver driver = new ChromeDriver();

        // Open Google
        driver.navigate().to("https://www.google.com");

        // Open Facebook
        driver.navigate().to("https://www.facebook.com");

        // Navigate back to Google
        driver.navigate().back();

        // Navigate forward to Facebook
        driver.navigate().forward();

        // Refresh the current page
        driver.navigate().refresh();

        // Close browser
        driver.quit();
    }
}
```

### Difference Between get() and navigate().to()

driver.get() accepts only a String URL, whereas driver.navigate().to() accepts both String and URL object parameters.


**Syntax**

```java
driver.get("https://www.google.com");

driver.navigate().to("https://www.google.com");

// Using URL object

URL url = new URL("https://www.google.com");

driver.navigate().to(url);
```

# Checkboxes and Alerts
- [Checkboxes](#checkboxes)
- [Alerts](#alerts)
  - [Simple Alert]
  - [Confirmation Alert]
  - [Prompt Alert]
  - [Alert Using Explicit Wait]
- [Authentication Popup](#authentication-popup)

---

## Checkboxes

- `click()` toggles a checkbox: it selects an unselected one and unselects a selected one.
- `isSelected()` returns `true` if the checkbox is currently selected, so it is used to check the state before clicking.

---

```java
public class CheckBox {

    public static void main(String[] args) throws InterruptedException {   // required because of Thread.sleep()

        WebDriver driver = new ChromeDriver();

        driver.get("https://testautomationpractice.blogspot.com/");

        // Implicit wait: applies to every element lookup in the script
        driver.manage().timeouts().implicitlyWait(Duration.ofSeconds(20));

        driver.manage().window().maximize();

        // 1. Select a specific checkbox: locate it using its own id and click it
        driver.findElement(By.xpath("//input[@id='sunday']")).click();
        Thread.sleep(2000);   // pause so the result can be seen

        // Locate ALL checkboxes: findElements() returns a list of all matching elements
        List<WebElement> checkBoxes = driver.findElements(
                By.xpath("//input[@class='form-check-input' and @type='checkbox']"));

        // 2. Select all checkboxes: loop through the list and click each one
        for (int i = 0; i < checkBoxes.size(); i++) {
            checkBoxes.get(i).click();   // get(i) returns the checkbox at index i
        }

        // Simplest way: the enhanced for loop does the same without using an index
         for (WebElement checkBox : checkBoxes) {
             checkBox.click();
         }

        Thread.sleep(2000);
   

        // 3. Select the last 3 checkboxes
        // Starting index = total size - number of checkboxes to select
        // Example: total checkboxes = 7, so starting index = 7 - 3 = 4
        for (int i = checkBoxes.size() - 3; i < checkBoxes.size(); i++) {
            checkBoxes.get(i).click();
            System.out.println(i);   // prints the index of the clicked checkbox
        }

        Thread.sleep(2000);

        // 4. Select the first 3 checkboxes
        // Indexes 0, 1 and 2 are the first three checkboxes
        for (int i = 0; i <= 2; i++) {
            checkBoxes.get(i).click();
            System.out.println(i);   
        }

        Thread.sleep(5000);    

        driver.quit();   // closes all browser windows and ends the session
    }
}
```

## Alerts

JavaScript alerts are **popups generated by the browser**, not part of the web page's DOM. Because of this, they cannot be inspected or located with `findElement()`. To work with an alert, Selenium must first switch the driver's focus to it using `driver.switchTo().alert()`, which returns an `Alert` object.

**Types of JavaScript alerts**

| Alert type | Description | Buttons / input |
|------------|-------------|-----------------|
| Simple alert | Shows a message only. | OK |
| Confirmation alert | Asks the user to confirm an action. | OK and Cancel |
| Prompt alert | Asks the user to enter some text. | Text box, OK and Cancel |

**Methods of the `Alert` interface**

| Method | Description |
|--------|-------------|
| `getText()` | Returns the message shown on the alert. |
| `accept()` | Closes the alert by clicking the OK button. |
| `dismiss()` | Closes the alert by clicking the Cancel button. |
| `sendKeys("text")` | Types text into the prompt alert's text box. |

```java
public class Alerts {

    public static void main(String[] args) throws InterruptedException {   // required because of Thread.sleep()

        WebDriver driver = new ChromeDriver();

        // Explicit wait declaration: wait up to 10 seconds for a condition (used in alert 4)
        WebDriverWait myWait = new WebDriverWait(driver, Duration.ofSeconds(10));

        driver.get("https://the-internet.herokuapp.com/javascript_alerts");

        // Implicit wait: applies to every element lookup in the script
        driver.manage().timeouts().implicitlyWait(Duration.ofSeconds(20));

        driver.manage().window().maximize();

        // 1. Simple alert: has only an OK button
        // Click the button that opens the simple alert
        driver.findElement(By.xpath("//button[@onclick='jsAlert()']")).click();

        Thread.sleep(5000);   // pause so the alert can be seen

        // Switch the driver's focus from the web page to the alert
        Alert myAlert = driver.switchTo().alert();

        // Read the message shown on the alert
        System.out.println(myAlert.getText());

        // Close the alert using the OK button
        myAlert.accept();

        // 2. Confirmation alert: has OK and Cancel buttons
        // Click the button that opens the confirmation alert
        driver.findElement(By.xpath("//button[@onclick='jsConfirm()']")).click();

        Thread.sleep(5000);

        // Switch the driver's focus to the alert
        myAlert = driver.switchTo().alert();

        // Use ONE of the following:
        // myAlert.accept();    // closes the alert using the OK button
        myAlert.dismiss();      // closes the alert using the Cancel button

        // 3. Prompt alert: has a text box along with OK and Cancel buttons
        // Click the button that opens the prompt alert
        driver.findElement(By.xpath("//button[@onclick='jsPrompt()']")).click();

        // Switch the driver's focus to the alert
        Alert myPromptAlert = driver.switchTo().alert();

        // Type the text into the alert's text box
        myPromptAlert.sendKeys("This is input");

        // Close the alert using the OK button (the entered text is submitted)
        myPromptAlert.accept();

        // 4. Alert using explicit wait
        // Instead of pausing with Thread.sleep(), WebDriverWait waits until the alert is present.
        // alertIsPresent() checks repeatedly until the alert appears and then returns the Alert
        // object, so switchTo().alert() is not needed.
        // If the alert does not appear within the timeout, a TimeoutException is thrown.
        driver.findElement(By.xpath("//button[@onclick='jsConfirm()']")).click();

        // Wait until the alert is present and capture it
        Alert waitedAlert = myWait.until(ExpectedConditions.alertIsPresent());

        // Read the message shown on the alert
        System.out.println(waitedAlert.getText());

        // Close the alert using the OK button
        waitedAlert.accept();

        driver.quit();   // closes all browser windows and ends the session
    }
}
```

---

## Authentication Popup

An authentication popup (basic authentication) is a **browser-level login popup** that asks for a username and password. It is not a JavaScript alert and not part of the web page, so neither `findElement()` nor `switchTo().alert()` can handle it.

The simplest solution is to pass the username and password **inside the URL** in this format:

```text
https://username:password@website-url
```

The browser sends the credentials automatically, so the popup does not appear.

```java
WebDriver driver = new ChromeDriver();

driver.manage().window().maximize();

// Normal URL: the authentication popup appears and cannot be handled by Selenium
// driver.get("https://the-internet.herokuapp.com/basic_auth");

// URL with credentials (username: admin, password: admin): the popup is bypassed
driver.get("https://admin:admin@the-internet.herokuapp.com/basic_auth");
```


---

# Frames and iFrames in Selenium

## Frames and iFrames

Frames and iFrames are used to display another HTML document within a web page. Each frame has its own DOM structure.

- Selenium cannot directly access elements inside a frame without switching to it.
- Before interacting with an element inside a frame, we need to switch the driver's focus to that frame.
- A frame inside another frame is called a nested frame.

### Difference Between Frame and iFrame

| Frame | iFrame |
|-------|--------|
| Uses the `<frame>` tag. | Uses the `<iframe>` tag. |
| Divides the browser window into multiple sections. | Embeds another HTML document within a web page. |
| Used inside the `<frameset>` tag. | Can be used inside the `<body>` tag. |
| Not supported in HTML5. | Supported in HTML5. |

---

## Frame Switching Methods

| Method | Description |
|--------|-------------|
| `frame(String nameOrId)` | Switches to a frame using its name or ID. |
| `frame(int index)` | Switches to a frame using its index, starting from 0. |
| `frame(WebElement element)` | Switches to a frame using its WebElement. |
| `defaultContent()` | Switches directly to the main page. |
| `parentFrame()` | Switches to the immediate parent frame. |

```java
// Switch using nameHandling Frames and Nested FramesHandling Frames and Nested Frames
driver.switchTo().frame("frameName");

// Switch using ID
driver.switchTo().frame("frameId");

// Switch using index
driver.switchTo().frame(0);

// Switch using WebElement
WebElement frame = driver.findElement(By.xpath("//iframe[@id='frame1']"));
driver.switchTo().frame(frame);

// Switch to the immediate parent frame
driver.switchTo().parentFrame();

// Switch directly to the main page
driver.switchTo().defaultContent();
```

### Finding the Number of Frames

```java
// Count frames
System.out.println(driver.findElements(By.tagName("frame")).size());

// Count iFrames
System.out.println(driver.findElements(By.tagName("iframe")).size());

// Count both frames and iFrames
System.out.println(driver.findElements(By.cssSelector("frame, iframe")).size());
```

These methods return the number of frames present in the current document.

---

## Handling Frames and Nested Frames

To access elements inside a nested frame, we must first switch to the parent frame and then to the child frame.

```text
                  Main Page
                      |
        +-------------+-------------+
        |             |             |
     Frame 1       Frame 2       Frame 3
                                    |
                                Inner Frame
                                    |
                                Web Elements
```

### Example

```java

public class Frames {

    public static void main(String[] args) {

        WebDriver driver = new ChromeDriver();

        WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(20));

        driver.get("https://ui.vision/demo/webtest/frames/");
        driver.manage().window().maximize();


        // Frame 1
        WebElement frame1 = wait.until(
                ExpectedConditions.presenceOfElementLocated(
                        By.xpath("//frame[@src='frame_1.html']")));

        driver.switchTo().frame(frame1);

        driver.findElement(By.xpath("//input[@type='text']"))
                .sendKeys("Welcome");

        driver.switchTo().defaultContent();


        // Frame 2
        WebElement frame2 = driver.findElement(
                By.xpath("//frame[@src='frame_2.html']"));

        driver.switchTo().frame(frame2);

        driver.findElement(By.name("mytext2"))
                .sendKeys("Frame 2 Input box");

        driver.switchTo().defaultContent();


        // Frame 3
        WebElement frame3 = driver.findElement(
                By.xpath("//frame[@src='frame_3.html']"));

        driver.switchTo().frame(frame3);

        driver.findElement(By.name("mytext3"))
                .sendKeys("Frame 3 Input box");


        // Switch to the inner frame of Frame 3
        driver.switchTo().frame(0);

        WebElement element = wait.until(
                ExpectedConditions.elementToBeClickable(
                        By.xpath("//div[@id='i9']//div[@class='AB7Lab Id5V1']")));

        element.click();


        // Switch from the inner frame to Frame 3
        driver.switchTo().parentFrame();

        // Switch from Frame 3 to the main page
        driver.switchTo().defaultContent();

        driver.quit();
    }
}
```


---

## Frames Using Explicit Wait

`frameToBeAvailableAndSwitchToIt()` waits until the specified frame is available and automatically switches the driver's focus to it.

```java
WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(20));

// Switch using locator
wait.until(ExpectedConditions.frameToBeAvailableAndSwitchToIt(
        By.xpath("//iframe[@id='frame1']")));

// Other supported parameters: name, ID, index and WebElement
```

### Important Points

- Frame indexes are based on the current document.
- XPath and CSS Selectors cannot locate elements across frame boundaries.
- Prefer stable IDs, names or WebElement locators instead of indexes.
- Avoid mixing implicit and explicit waits.

---

# Dropdowns in Selenium

- [Select Dropdown](#1-select-dropdown)
- [Bootstrap Dropdown](#2-bootstrap-dropdown)
- [Hidden Dropdown](#3-hidden-dropdown)

A dropdown is a web element that allows users to select one or multiple options from a list of available options.

## Types of Dropdowns

| Type | Description |
|------|-------------|
| Select Dropdown | Created using HTML `<select>` and `<option>` tags. |
| Bootstrap / Custom Dropdown | Created using tags such as `<div>`, `<button>`, `<ul>` and `<li>`. |
| Hidden Dropdown | Options are initially hidden and become visible after an action. |

Hidden dropdowns can also be custom or Bootstrap dropdowns.

---

## 1. Select Dropdown

Selenium provides the `Select` class to handle dropdowns created using the HTML `<select>` tag.

- It accepts a WebElement as a constructor parameter.
- It supports single-select and multi-select dropdowns.

### HTML Structure

```html
<select id="country">
    <option value="india">India</option>
    <option value="japan">Japan</option>
    <option value="france">France</option>
</select>
```

### Methods of Select Class

| Method | Description |
|--------|-------------|
| `selectByVisibleText()` | Selects an option using its displayed text. |
| `selectByValue()` | Selects an option using its value attribute. |
| `selectByIndex()` | Selects an option using its index, starting from 0. |
| `getOptions()` | Returns all available options as a List of WebElements. |
| `getFirstSelectedOption()` | Returns the first selected option as a WebElement. |
| `getAllSelectedOptions()` | Returns all selected options as a List of WebElements. |
| `isMultiple()` | Checks whether multiple options can be selected. |
| `deselectByVisibleText()` | Deselects an option using its displayed text. |
| `deselectByValue()` | Deselects an option using its value attribute. |
| `deselectByIndex()` | Deselects an option using its index. |
| `deselectAll()` | Deselects all selected options. |

### Example

```java
public class SelectDropdown {

    public static void main(String[] args) {

        WebDriver driver = new ChromeDriver();

        driver.manage().timeouts().implicitlyWait(Duration.ofSeconds(10));

        driver.get("https://testautomationpractice.blogspot.com/");
        driver.manage().window().maximize();


        // Locate the dropdown element
        WebElement drpCountryElement = driver.findElement(
                By.xpath("//select[@id='country']"));

        // Create an object of the Select class
        Select drpCountry = new Select(drpCountryElement);


        // Select an option using visible text
        drpCountry.selectByVisibleText("France");

        // Select an option using value
        drpCountry.selectByValue("japan");

        // Select an option using index
        drpCountry.selectByIndex(1);


        // Capture all available options
        List<WebElement> options = drpCountry.getOptions();

        System.out.println("Number of options: " + options.size());


        // Print options using normal for loop
        for (int i = 0; i < options.size(); i++) {

            System.out.println(options.get(i).getText());
        }


        // Alternatively, print options using enhanced for loop
        for (WebElement option : options) {

            System.out.println(option.getText());
        }


        // Get the currently selected option
        System.out.println(drpCountry.getFirstSelectedOption().getText());


        // Check whether multiple selections are allowed
        System.out.println(drpCountry.isMultiple());

        driver.quit();
    }
}
```

### Multi-Select Dropdown

A multi-select dropdown allows users to select more than one option at a time. It contains the `multiple` attribute in the `<select>` tag.

```html
<select id="colors" multiple>
    <option value="red">Red</option>
    <option value="blue">Blue</option>
    <option value="green">Green</option>
</select>
```

```java
Select colors = new Select(driver.findElement(By.id("colors")));

// Check whether multiple selections are supported
if (colors.isMultiple()) {

    // Select multiple options
    colors.selectByVisibleText("Red");
    colors.selectByValue("blue");
    colors.selectByIndex(2);

    // Capture all selected options
    List<WebElement> selectedOptions = colors.getAllSelectedOptions();

    for (WebElement option : selectedOptions) {

        System.out.println(option.getText());
    }

    // Deselect options
    colors.deselectByVisibleText("Red");
    colors.deselectByValue("blue");
    colors.deselectByIndex(2);

    // Deselect all options
    colors.deselectAll();
}
```

---

## 2. Bootstrap Dropdown

Bootstrap and custom dropdowns generally do not use the HTML `<select>` tag. Therefore, they are handled using normal WebElement methods instead of the `Select` class.

### Steps

1. Locate and click on the dropdown.
2. Capture all available options using `findElements()`.
3. Compare the option text with the required value.
4. Click on the matching option.

### Example

The DemoQA example below uses a React-based custom dropdown, which follows the same handling approach as Bootstrap dropdowns.

```java

        WebDriver driver = new ChromeDriver();

        WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));

        driver.get("https://demoqa.com/select-menu");
        driver.manage().window().maximize();


        // Click on the dropdown
        wait.until(ExpectedConditions.elementToBeClickable(
                By.id("withOptGroup"))).click();


        // Capture all visible dropdown options
        List<WebElement> dropdownOptions = wait.until(
                ExpectedConditions.visibilityOfAllElementsLocatedBy(
                        By.xpath("//div[@role='listbox']//div[@role='option']")));


        // Count total options
        System.out.println("Total Dropdown Options: " + dropdownOptions.size());


        // Print all available options
        for (WebElement option : dropdownOptions) {

            System.out.println(option.getText());
        }


        // Select the required option
        for (WebElement option : dropdownOptions) {

            if (option.getText().equals("Group 1, option 1")) {

                option.click();

                break;
            }
        }

```

### Selecting an Option Directly

Instead of iterating through all options, we can directly locate the required option using its text.

```java
driver.findElement(By.id("withOptGroup")).click();

driver.findElement(By.xpath(
        "//div[@role='option']"))
        .click();
```

---

## 3. Hidden Dropdown

In a hidden dropdown, options may already exist in the DOM but remain invisible, or they may be dynamically added to the DOM after opening the dropdown.

The handling approach is similar to custom dropdowns, but we need to ensure that the options are visible before interacting with them.

### Example

```java
// Open the Employment Status dropdown on the OrangeHRM PIM page
wait.until(ExpectedConditions.elementToBeClickable(
        By.xpath("//label[text()='Employment Status']/../following-sibling::div")))
        .click();

// Wait until dropdown options are visible
List<WebElement> options = wait.until(
        ExpectedConditions.visibilityOfAllElementsLocatedBy(
                By.xpath("//div[@role='listbox']//div[@role='option']")));

// Select the required option
for (WebElement option : options) {

    if (option.getText().equals("Full-Time Permanent")) {

        option.click();

        break;
    }
}
```

---
## Dynamic Pagination in Selenium

### 1. Theory

- Pagination splits records across multiple pages. In dynamic pagination, the total number of pages can change when records are added, removed, or filtered.
- Read the total page count from the UI when available. If the UI only shows a **Next** button, continue until it is disabled.
- After clicking **Next**, wait for the new page’s records to load before reading them.

### 2. Syntax

```java
int totalPages = Integer.parseInt(driver.findElement(totalPagesLocator).getText().trim());

List<WebElement> rows = driver.findElements(rowLocator);
int recordsOnPage = rows.size();

driver.findElement(nextButtonLocator).click();

// Use this wait when the table replaces its rows after navigation.
wait.until(ExpectedConditions.stalenessOf(rows.get(0)));
```

### 3. Example

```java

            WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
            driver.get("https://example.com/orders"); // Replace with your test page URL.

            By orderRows = By.cssSelector("#orders tbody tr");
            By nextButton = By.id("next-page");

            // Read the total number of pages displayed on the orders page.
            int totalPages = Integer.parseInt(wait.until(
                    ExpectedConditions.visibilityOfElementLocated(By.id("total-pages")))
                    .getText().trim());

            int totalRecords = 0;

            for (int page = 1; page <= totalPages; page++) {
                // Read and count all order records on the current page.
                List<WebElement> rows = wait.until(
                        ExpectedConditions.visibilityOfAllElementsLocatedBy(orderRows));

                for (WebElement row : rows) {
                    System.out.println(row.getText());
                }
                totalRecords += rows.size();

                if (page < totalPages) {
                    driver.findElement(nextButton).click();

                    // This table replaces its rows after navigation. Wait for the old row to detach.
                    wait.until(ExpectedConditions.stalenessOf(rows.get(0)));
                }
            }

            System.out.println("Total records across all pages: " + totalRecords);
```

## JavaScriptExecutor in Selenium

### 1. Theory

- `JavascriptExecutor` is a Selenium interface that lets Java code run JavaScript in the browser.
- Use it when a test specifically needs to interact with the DOM. For normal user flows, prefer `click()` and `sendKeys()` because JavaScript can bypass Selenium’s visibility and interactability checks.

### 2. Syntax

```java
JavascriptExecutor js = (JavascriptExecutor) driver;

js.executeScript("arguments[0].click();", button);
js.executeScript("arguments[0].setattribute('Value','Akshay')",Element);
```

### 3. Real-World Scenario

```java

   		     WebDriver driver = new ChromeDriver();

            // Open a test page with a search field and a Search button.
            driver.get("https://example.com/products"); // Replace with your test page URL.

            WebElement searchInput = driver.findElement(By.id("search"));
            WebElement searchButton = driver.findElement(By.id("search-button"));

            JavascriptExecutor js = (JavascriptExecutor) driver;

            // Set the search text. arguments[0] is the input and arguments[1] is the text.
            // Fire the input event so the page can react to the new value.
            js.executeScript("arguments[0].setattribute('Value','Akshay'),inputbox);

            // Click the Search button using JavaScript.
            js.executeScript("arguments[0].click();", searchButton);

```


## Scrolling in Selenium Using JavaScriptExecutor

### 1. Theory

`JavascriptExecutor` lets Selenium run JavaScript in the browser. Use it when a test needs to scroll to a specific position, bring an element into view, or reach the top or bottom of a page.

### 2. Syntax

```java
JavascriptExecutor js = (JavascriptExecutor) driver;

// Scroll down by 500 pixels from the current position. Use -500 to scroll up.
js.executeScript("window.scrollBy(0, 500);");

// Bring the element into view and align it near the center of the viewport.
js.executeScript("arguments[0].scrollIntoView()", element);

// Scroll to the bottom of the page.
js.executeScript("window.scrollTo(0, document.scrollingElement.scrollHeight);");

// Return to the top of the page.
js.executeScript("window.scrollTo(0, 0);");
```

### 3. Example

```java
	        WebDriver driver = new ChromeDriver();
            // Replace the URL and element ID with those from your test page.
            driver.get("https://example.com/products");

            JavascriptExecutor js = (JavascriptExecutor) driver;

            // Save the starting vertical position so we can return to it later.
            Number initialPosition = (Number) js.executeScript("return window.scrollY;");

            // Scroll down 500 pixels to view more of the product page.
            js.executeScript("window.scrollBy(0, 500);");

            // Bring the reviews section into view.
            WebElement reviews = driver.findElement(By.id("reviews"));
            js.executeScript("arguments[0].scrollIntoView();", reviews);

            // Scroll to the bottom to reach the footer.
            js.executeScript("window.scrollTo(0, document.scrollingElement.scrollHeight);");

            // Return to the saved vertical position.
            js.executeScript("window.scrollTo(0, arguments[0]);", initialPosition);
        
```
## Zoom In and Out Using JavaScriptExecutor

### 1. Theory

Use `JavascriptExecutor` to set the CSS `zoom` property and resize page content during a layout test. `125%` zooms in, `80%` zooms out, and `100%` returns the content to its normal size. This changes the page content while the browser's own zoom setting stays the same.

### 2. Syntax

```java
JavascriptExecutor js = (JavascriptExecutor) driver;

js.executeScript("document.body.style.zoom = '125%';"); // Zoom in
js.executeScript("document.body.style.zoom = '80%';");  // Zoom out
js.executeScript("document.body.style.zoom = '100%';"); // Reset
```

### 3. Example

```java

       	  WebDriver driver = new ChromeDriver();

            driver.get("https://example.com/checkout");
            JavascriptExecutor js = (JavascriptExecutor) driver;
           
            // Zoom in and check whether Selenium considers the button displayed.
            js.executeScript("document.body.style.zoom = '125%';");
 
            // Zoom out and check the same button again.
            js.executeScript("document.body.style.zoom = '80%';");
            
            // Return the page to normal size.
            js.executeScript("document.body.style.zoom = '100%';");
        
```

## Uploading Single and Multiple Files in Selenium

### 1. Theory

- Selenium selects files by passing their **absolute paths** to an HTML `<input type="file">` using `sendKeys()`. This skips the operating system’s file picker.
- To select multiple files in one call, the input must have the `multiple` attribute. Separate the file paths with `\n`.
- Selecting files fills the input. If the page has an **Upload** button, click it to submit the selected files.

### 2. Syntax

```java
WebElement fileInput = driver.findElement(By.cssSelector("input[type='file']"));

// Select one file.
fileInput.sendKeys("C:\\TestFiles\\invoice.pdf");

// Select multiple files in a single call.
fileInput.sendKeys("C:\\TestFiles\\invoice.pdf\nC:\\TestFiles\\receipt.pdf");
```

### 3. Real-World Scenario

```java

WebDriver driver = new ChromeDriver();

// Open a test page where users attach documents 
driver.get("https://example.com/expense-claim"); // Replace with your test URL.

// Locate the file input that supports multiple attachments.
WebElement attachments = driver.findElement(
        By.cssSelector("input[type='file'][multiple]"));

// Select the invoice and receipt. Use absolute paths to files on your machine.
String invoice = "C:\\TestFiles\\invoice.pdf";
String receipt = "C:\\TestFiles\\receipt.pdf";
attachments.sendKeys(invoice + "\n" + receipt);

// Submit both selected files.
driver.findElement(By.id("upload-button")).click();
       
```
## Capturing Screenshots in Selenium

### 1. Theory

Screenshots help you see what was on the page when a test failed.

| Screenshot type | What it captures | When to use it |
| --- | --- | --- |
| Viewport | The visible part of the page | Capture what the user sees before scrolling |
| Full page | The entire page, including content below the visible area | Review a long page, including its footer |
| Specific area | A rectangular region cropped from a screenshot | Capture only part of a banner, chart, or table |
| WebElement | A located element, including a section that wraps multiple elements | Capture a form, button, or error message |

### Syntax

```java
TakesScreenshot SS = (TakesScreenshot) driver;

// Way 1: renameTo() returns true on success and false on failure.
File source1 = SS.getScreenshotAs(OutputType.FILE);
File destination1 = new File("homepage-rename.png");
boolean saved = source1.renameTo(destination1);
System.out.println("Saved using renameTo(): " + saved);

// Way 2: Files.move() throws IOException if the move fails.
// REPLACE_EXISTING overwrites a file with the same name.
File source2 = ss.getScreenshotAs(OutputType.FILE);
File destination2 = new File("homepage-move.png");
Files.move(source2.toPath(), destination2.toPath(),
        StandardCopyOption.REPLACE_EXISTING);
```

### example --

```java
// 1. Capture the full page, including content below the viewport.
File source = driver.getFullPageScreenshotAs(OutputType.FILE);
File destination = new File("full-page.png");
boolean fullPageSaved = source.renameTo(destination);

// 2. Crop a specific area from the viewport using x, y, width, and height.
File viewport = driver.getScreenshotAs(OutputType.FILE);
BufferedImage image = ImageIO.read(viewport);
BufferedImage area = image.getSubimage(0, 0, 200, 100);

// Write the cropped image to a temporary file before moving it.
source = File.createTempFile("screenshot-area-", ".png");
ImageIO.write(area, "png", source);
destination = new File("specific-area.png");
boolean areaSaved = source.renameTo(destination);

// 3. Capture a single WebElement.
WebElement heading = driver.findElement(By.tagName("h1"));
source = heading.getScreenshotAs(OutputType.FILE);
destination = new File("heading.png");
boolean elementSaved = source.renameTo(destination);

// renameTo() returns true when the file is moved successfully.
System.out.println("Full page saved: " + fullPageSaved);
System.out.println("Specific area saved: " + areaSaved);
System.out.println("WebElement saved: " + elementSaved);
```

## Browser options


## Browser Options in Selenium

### 1. Options Classes

Options classes configure a browser **before** Selenium starts it. Use them to set startup arguments, browser preferences, and session capabilities.

| Browser | Options class | Driver initialization |
| --- | --- | --- |
| Chrome | `ChromeOptions` | `new ChromeDriver(chromeOptions)` |
| Edge | `EdgeOptions` | `new EdgeDriver(edgeOptions)` |
| Firefox | `FirefoxOptions` | `new FirefoxDriver(firefoxOptions)` |

```java
ChromeOptions options = new ChromeOptions();
options.addArguments("--start-maximized");
WebDriver driver = new ChromeDriver(options);
```

### 2. Headless Testing

Headless mode runs the browser without a visible window. It is useful for running smoke and regression tests in CI pipelines such as Jenkins.

- **Advantages** — Runs on machines without a desktop and supports unattended test execution. Selenium can still capture screenshots.
- **Disadvantages** — You cannot watch the test as it runs. Set a consistent window size so your app loads the intended responsive layout.

```java
// Chrome
ChromeOptions chromeOptions = new ChromeOptions();
chromeOptions.addArguments("--headless");

// Edge
EdgeOptions edgeOptions = new EdgeOptions();
edgeOptions.addArguments("--headless");

// Firefox
FirefoxOptions firefoxOptions = new FirefoxOptions();
firefoxOptions.addArguments("-headless");
```

### 3. Handling SSL/TLS Certificate Warnings

A browser can show a warning when an HTTPS site uses a self-signed, expired, or otherwise untrusted certificate. For a trusted test environment, set `acceptInsecureCerts` before creating the driver. The setting applies to the entire browser session and is available on all three options classes.

```java
ChromeOptions options = new ChromeOptions();
options.setAcceptInsecureCerts(true);

WebDriver driver = new ChromeDriver(options);
```

### 4. Hiding the Chrome Automation Banner

Exclude ChromeDriver’s `enable-automation` startup switch to suppress the **Chrome is being controlled by automated test software** banner in a visible test window.

```java
ChromeOptions options = new ChromeOptions();
options.setExperimentalOption("excludeSwitches", List.of("enable-automation"));

WebDriver driver = new ChromeDriver(options);
```

### 5. Incognito Mode

Use `--incognito` to open Chrome in a private browsing session. This is useful when testing first-time visitor flows without existing sign-in cookies.

```java
ChromeOptions options = new ChromeOptions();
options.addArguments("--incognito");

WebDriver driver = new ChromeDriver(options);
```

### 6. Real-World Scenario

```java

        ChromeOptions options = new ChromeOptions();

        // Run a login smoke test in CI using a consistent desktop window size.
        options.addArguments("--headless", "--window-size=1920,1080");

        // Start a private session to test the first-time login flow.
        options.addArguments("--incognito");

        // Accept the self-signed certificate used by this trusted test environment.
        options.setAcceptInsecureCerts(true);

        WebDriver driver = new ChromeDriver(options);
        
            // Replace this URL with your staging login page.
            driver.get("https://staging.example.com/login");
            System.out.println(driver.getTitle());
        
```
## Loading a Chrome Extension in Selenium  Enable the entension in run time

### 1. Theory

Use `ChromeOptions.addExtensions()` when a test needs a Chrome extension. Pass the extension’s `.crx` file to `ChromeOptions` before creating the driver. ChromeDriver loads the extension when the browser starts.

#### One-Time Manual Setup

1. Install a trusted CRX extractor or downloader in your regular Chrome browser.
2. Manually install the extension you want to use in your test.
3. Use the extractor or downloader to save the target extension as a `.crx` file.  // download the CRX extension for the file
4. Pass the absolute path of the `.crx` file to `ChromeOptions` in your Selenium script.

### 2. Syntax

```java
ChromeOptions options = new ChromeOptions();
options.addExtensions(new File("C:\\TestExtensions\\my-extension.crx"));

WebDriver driver = new ChromeDriver(options);
```

### 3. Real-World Scenario

```java

        // Use your team's QA extension to test an internal dashboard.
        File extension = new File("C:\\TestExtensions\\qa-helper.crx");

        // Add the extension before starting Chrome.
        ChromeOptions options = new ChromeOptions();
        options.addExtensions(extension);

        WebDriver driver = new ChromeDriver(options);
    
            // Replace this URL with the dashboard that uses the extension.
            driver.get("https://example.com/dashboard");
        
```


## Checking Broken Links in Selenium

### 1. Theory

A **broken link** points to a page or resource that cannot be reached. For example, `404 Not Found` means the destination is missing.

Use Selenium to get the link URL, then use `HttpURLConnection` to send a request and check the response code. Use `>= 400` to flag HTTP errors. A `403` can mean access is denied, and a `500` means the server failed to respond successfully.

### 2. Syntax

```java
HttpURLConnection connection =
        (HttpURLConnection) URI.create(url).toURL().openConnection();

connection.connect();
int statusCode = connection.getResponseCode();
connection.disconnect();
```

### 3. Real-World Scenario

```java
// Check links on a public page, such as the Help or Contact page.
for (WebElement link : driver.findElements(By.cssSelector("a[href]"))) {
    String url = link.getAttribute("href");

    // Check only HTTP and HTTPS links.
    if (url == null || (!url.startsWith("http://") && !url.startsWith("https://"))) {
        continue;
    }

    HttpURLConnection connection =
            (HttpURLConnection) URI.create(url).toURL().openConnection();

    try {
        // Connect to the link and read the HTTP status code.
        connection.setConnectTimeout(5000);
        connection.setReadTimeout(5000);
        connection.connect();
        int statusCode = connection.getResponseCode();

        // Flag HTTP errors, including 404.
        if (statusCode >= 400) {
            System.out.println("Link error (" + statusCode + "): " + url);
        } else {
            System.out.println("No HTTP error (" + statusCode + "): " + url);
        }
    } catch (IOException e) {
        // Report connection failures and continue with the next link.
        System.out.println("Could not connect: " + url);
    } finally {
        connection.disconnect();
    }
}
```


# Excel Handling in Selenium (Apache POI)

- [Theory](#1-theory)
- [Setup](#2-setup)
- [Reading Data from Excel](#3-reading-data-from-excel)
- [Writing Data into Excel](#4-writing-data-into-excel)
- [Writing Dynamic Data into Excel](#5-writing-dynamic-data-into-excel)
- [Important Points](#6-important-points)

---

## 1. Theory

- Selenium cannot read or write Excel files by itself. We use the **Apache POI** library (a Java library for Microsoft Office files).
- Excel handling is mainly used for **data-driven testing**: the test data (usernames, passwords, etc.) is kept in an Excel file instead of being hard-coded in the script.

| POI classes | Excel file type |
|---|---|
| XSSF (`XSSFWorkbook`, `XSSFSheet`, `XSSFRow`, `XSSFCell`) | `.xlsx` (Excel 2007 and later) |
| HSSF (`HSSFWorkbook`, `HSSFSheet`, `HSSFRow`, `HSSFCell`) | `.xls` (Excel 97-2003) |

### Excel File Structure

```text
Excel File ==> Workbook ==> Sheets ==> Rows ==> Cells

   demo.xlsx
      |
   Workbook
      |
   Sheet1 ---- Sheet2 ---- Sheet3
      |
   Row 0 ---- Row 1 ---- Row 2
      |
   Cell 0 ---- Cell 1 ---- Cell 2
```

| Class | Purpose |
|---|---|
| `FileInputStream` | Opens the Excel file in **read** mode. |
| `FileOutputStream` | Opens (creates) the Excel file in **write** mode. |
| `XSSFWorkbook` | Represents the whole Excel file. |
| `XSSFSheet` | Represents one sheet of the workbook. |
| `XSSFRow` | Represents one row of a sheet. |
| `XSSFCell` | Represents one cell of a row. |

---

## 2. Setup

Add the following dependencies in `pom.xml` (use the latest 5.x version from Maven Central).

```xml
<dependency>
    <groupId>org.apache.poi</groupId>
    <artifactId>poi</artifactId>
    <version>LATEST_5.x_VERSION</version>
</dependency>

<dependency>
    <groupId>org.apache.poi</groupId>
    <artifactId>poi-ooxml</artifactId>
    <version>LATEST_5.x_VERSION</version>
</dependency>
```

- `poi` handles `.xls` files.
- `poi-ooxml` is required for `.xlsx` files (the XSSF classes).
- Both must use the same version.

---

## 3. Reading Data from Excel

**Steps**

1. Open the file using `FileInputStream`.
2. Create the `XSSFWorkbook` object from the stream.
3. Get the sheet using `getSheet("name")` or `getSheetAt(index)`.
4. Get the row using `getRow(index)`.
5. Get the cell using `getCell(index)`.
6. Close the workbook and the stream.

```java
public class ReadingDataFromExcel {

    public static void main(String[] args) throws IOException {

        // user.dir = path of the current project; the file is inside the testdata folder
        FileInputStream file = new FileInputStream(
                System.getProperty("user.dir") + "\\testdata\\demo.xlsx");

        // Workbook ==> Sheet ==> Row ==> Cell
        XSSFWorkbook workbook = new XSSFWorkbook(file);

        XSSFSheet sheet = workbook.getSheet("Sheet1");     // or workbook.getSheetAt(0)

        int totalRows = sheet.getLastRowNum();             // index of the LAST row (starts from 0)
        int totalCells = sheet.getRow(0).getLastCellNum(); // NUMBER of cells in the row

        System.out.println("Total rows  : " + totalRows);
        System.out.println("Total cells : " + totalCells);

        for (int r = 0; r <= totalRows; r++) {             // <=  because totalRows is an index

            XSSFRow currentRow = sheet.getRow(r);

            for (int c = 0; c < totalCells; c++) {         // <   because totalCells is a count

                XSSFCell cell = currentRow.getCell(c);

                System.out.print(cell.toString() + "\t");
            }
            System.out.println();                          // new line after every row
        }

        workbook.close();
        file.close();
    }
}
```

### getLastRowNum() vs getLastCellNum()

| Method | Returns | Loop condition |
|---|---|---|
| `getLastRowNum()` | Index of the last row (starts from **0**), so total rows = value + 1 | `r <= totalRows` |
| `getLastCellNum()` | Total number of cells (last cell index + 1) | `c < totalCells` |

> Example: a sheet with 5 rows and 3 columns gives `getLastRowNum() = 4` and `getLastCellNum() = 3`.

---

## 4. Writing Data into Excel

**Steps**

1. Create the file using `FileOutputStream`.
2. Create a new `XSSFWorkbook`.
3. Create a sheet using `createSheet("name")`.
4. Create a row using `createRow(index)`.
5. Create a cell using `createCell(index)` and set its value using `setCellValue()`.
6. Write the workbook into the file using `workbook.write(file)`.
7. Close the workbook and the stream.

```java
public class WritingDataIntoExcel {

    public static void main(String[] args) throws IOException {

        // Excel File ==> Workbook ==> Sheets ==> Rows ==> Cells
        FileOutputStream file = new FileOutputStream(
                System.getProperty("user.dir") + "\\testdata\\newdata.xlsx");

        XSSFWorkbook workbook = new XSSFWorkbook();

        XSSFSheet sheet = workbook.createSheet("Data");

        XSSFRow row1 = sheet.createRow(0);
        row1.createCell(0).setCellValue("Java");
        row1.createCell(1).setCellValue(21);
        row1.createCell(2).setCellValue("Automation");

        XSSFRow row2 = sheet.createRow(1);
        row2.createCell(0).setCellValue("Python");
        row2.createCell(1).setCellValue(3);
        row2.createCell(2).setCellValue("Pandas");

        XSSFRow row3 = sheet.createRow(2);
        row3.createCell(0).setCellValue("HTML");
        row3.createCell(1).setCellValue(5);
        row3.createCell(2).setCellValue("CSS");

        workbook.write(file);     // mandatory: without this nothing is saved in the file

        workbook.close();
        file.close();

        System.out.println("File is Created.........");
    }
}
```

`setCellValue()` is overloaded, so the same method accepts `String`, `double`/`int`, `boolean` and `Date` values.

---

## 5. Writing Dynamic Data into Excel

The number of rows, the number of cells and the cell values are taken from the user at run time using `Scanner`.

```java
public class WritingDynamicDataExcel {

    public static void main(String[] args) throws IOException {

        FileOutputStream file = new FileOutputStream(
                System.getProperty("user.dir") + "\\testdata\\myfile_dynamic.xlsx");

        XSSFWorkbook workbook = new XSSFWorkbook();
        XSSFSheet sheet = workbook.createSheet("DynamicData");

        Scanner sc = new Scanner(System.in);

        System.out.println("Enter how many rows ==");
        int noOfRows = sc.nextInt();

        System.out.println("Enter how many cells ==");
        int noOfCells = sc.nextInt();

        // r < noOfRows and c < noOfCells : rows and cells start from index 0
        for (int r = 0; r < noOfRows; r++) {

            XSSFRow currentRow = sheet.createRow(r);

            for (int c = 0; c < noOfCells; c++) {

                XSSFCell cell = currentRow.createCell(c);

                cell.setCellValue(sc.next());   // next() reads one word (no spaces) at a time
            }
        }

        workbook.write(file);

        workbook.close();
        file.close();
        sc.close();

        System.out.println("File is Created.........");
    }
}
```

> Example: for 2 rows and 3 cells, the user has to enter 6 values (one per cell).

---

## 6. Important Points

| Point | Explanation |
|---|---|
| Off-by-one error | Use `<` with a **count** (`noOfRows`, `totalCells`) and `<=` with an **index** (`getLastRowNum()`). Using `<=` with a count creates one extra row/cell. |
| `NullPointerException` | `getRow()` / `getCell()` returns `null` for an empty or never-created row/cell. Check for `null` before using it. |
| Numeric cells | `cell.toString()` prints `21` as `21.0`. Use `getNumericCellValue()` or `DataFormatter` to get the value as it appears in Excel. |
| Typed getters | `getStringCellValue()`, `getNumericCellValue()`, `getBooleanCellValue()`. Using the wrong one throws `IllegalStateException`. |
| File path | `\\` works only on Windows. `File.separator` works on all operating systems. |
| Close the resources | Always close the workbook and the stream. Keep the Excel file closed (not open in Excel) while the script runs. |
| `workbook.write()` | Mandatory when writing, otherwise the file stays empty. |

```java
// Reading any cell as it looks in Excel (21 instead of 21.0, empty cell returns "")
DataFormatter formatter = new DataFormatter();
String value = formatter.formatCellValue(cell);

// Operating-system independent path
String path = System.getProperty("user.dir") + File.separator + "testdata" + File.separator + "demo.xlsx";
```

---

# TestNG Framework

- [What is TestNG](#what-is-testng)
- [Setting Up TestNG](#setting-up-testng)
- [The @Test Annotation and Priority](#the-test-annotation-and-priority)
- [TestNG Annotations](#testng-annotations)
- [Assertions](#assertions)
- [Dependent Tests](#dependent-tests)
- [Grouping](#grouping)
- [Running Tests with XML File](#running-tests-with-xml-file)
- [Parameterization](#parameterization)
- [Parallel Testing](#parallel-testing)
- [TestNG Listeners](#testng-listeners)

---

## What is TestNG

- TestNG stands for **Test Next Generation**. It is a testing framework inspired by JUnit and NUnit.
- Selenium only automates the browser. It has no way to organize test cases, set their execution order, validate results or create reports. TestNG provides all of these.

### Advantages of TestNG

- Annotations make test cases easy to write and organize.
- Execution order can be controlled using `priority` and `dependsOnMethods`.
- Test cases can be grouped (sanity, regression, etc.) and run group-wise.
- Assertions are available for validations (hard and soft).
- Data-driven testing is possible using `@DataProvider`.
- Parameters can be passed from the XML file.
- Parallel execution is supported (cross-browser testing).
- HTML reports are generated automatically.
- Listeners help to customize reporting and take actions on pass, fail or skip.

---

## Setting Up TestNG

TestNG can be set up in **2 ways**.

**1. By adding the TestNG library to the project**
- Project > Build Path > Add Library > TestNG.
- The TestNG plugin must be installed in Eclipse (Eclipse Marketplace) to run tests using **Run As > TestNG Test**.

**2. By adding the TestNG dependency in `pom.xml`** (Maven project)

```xml
<dependency>
    <groupId>org.testng</groupId>
    <artifactId>testng</artifactId>
    <version>LATEST_7.x_VERSION</version>
    <scope>test</scope>   <!-- keep scope=test only if the tests are inside src/test/java -->
</dependency>
```

---

## The @Test Annotation and Priority

- `@Test` marks a method as a test case. A `main()` method is not needed.
- TestNG executes only the methods that have the `@Test` annotation. Methods without it are ignored.
- By default TestNG executes the test methods in **alphabetical order** of the method names.
- `priority` controls the order of execution.

```java
@Test(priority = 1)
void openApp() { }
```

### Priority Rules

| Rule | Explanation |
|---|---|
| Lower number runs first | `priority = 1` runs before `priority = 2`. |
| Default priority is `0` | A method without a priority runs before the methods having priority 1, 2, 3... |
| Negative numbers are allowed | `priority = -1` runs before the default priority `0`. |
| Same priority | The methods with the same priority run in alphabetical order. |
| Different priorities | Once priorities are given, the alphabetical order is not considered between them. |

```java
public class FirstTestCase {

    @Test(priority = 2)
    void Login() {
        System.out.println("Login--------2");
    }

    @Test(priority = 3)
    void Logout() {
        System.out.println("Logout--------3");
    }

    @Test(priority = 1)
    void openApp() {
        System.out.println("Opening app--------1");
    }
}
```

**Output**

```text
Opening app--------1
Login--------2
Logout--------3
```

---

## TestNG Annotations

| Annotation | When it runs |
|---|---|
| `@BeforeSuite` | Once, before all the tests of the suite. |
| `@BeforeTest` | Before the `<test>` tag of the XML file. |
| `@BeforeClass` | Once, before the first method of the class. |
| `@BeforeMethod` | Before **every** `@Test` method. |
| `@Test` | The test case itself. |
| `@AfterMethod` | After **every** `@Test` method. |
| `@AfterClass` | Once, after the last method of the class. |
| `@AfterTest` | After the `<test>` tag of the XML file. |
| `@AfterSuite` | Once, after all the tests of the suite. |

(`@BeforeGroups` and `@AfterGroups` also exist and run before the first / after the last method of a group.)

### Annotations Hierarchy (Execution Order)

```text
@BeforeSuite
   @BeforeTest
      @BeforeClass
         @BeforeMethod
            @Test
         @AfterMethod
      @AfterClass
   @AfterTest
@AfterSuite
```

### Example

```java
public class AnnotationsDemo1 {

    @BeforeMethod
    void login() {
        System.out.println("This is login");
    }

    @Test(priority = 1)
    void search() {
        System.out.println("This is search");
    }

    @AfterMethod
    void logout() {
        System.out.println("This is logout");
    }

    @Test(priority = 2)
    void advSearch() {
        System.out.println("This is adv Search");
    }
}
```

**Output**

```text
This is login
This is search
This is logout
This is login
This is adv Search
This is logout
```

`@BeforeMethod` and `@AfterMethod` run once around **each** test method, so login and logout run twice here.

### Using Annotations with Selenium

Launching the browser in `@BeforeClass` and closing it in `@AfterClass` keeps the test methods clean and independent of `Close()` or `openApp()` test methods.

```java
public class OrangeHRMTest {

    WebDriver driver;

    @BeforeClass
    void setup() {
        driver = new ChromeDriver();
        driver.manage().timeouts().implicitlyWait(Duration.ofSeconds(10));
        driver.get("https://opensource-demo.orangehrmlive.com/web/index.php/auth/login");
        driver.manage().window().maximize();
    }

    @Test(priority = 1)
    void testLogo() {
        boolean status = driver.findElement(By.xpath("//img[@alt='company-branding']")).isDisplayed();
        Assert.assertTrue(status);
    }

    @Test(priority = 2)
    void testLogin() {
        driver.findElement(By.xpath("//input[@placeholder='Username']")).sendKeys("Admin");
        driver.findElement(By.xpath("//input[@placeholder='Password']")).sendKeys("admin123");
        driver.findElement(By.xpath("//button[normalize-space()='Login']")).click();
    }

    @AfterClass
    void tearDown() {
        driver.quit();
    }
}
```

---

## Assertions

An assertion is a **validation point**. It compares the expected result with the actual result and decides whether the test passes or fails.

**Why assertions are required**

- A TestNG test is marked **passed** if no exception occurs, even if our own `if / else` prints "Test Failed".
- When an assertion fails, it throws an `AssertionError` and the test is marked **failed**.

```java
public class AssertionsDemo {

    @Test
    void testTitle() {

        String exp_title = "Opencart";
        String act_title = "Openshop";

        // Only prints a message. TestNG still marks this test as PASSED.
        if (exp_title.equals(act_title)) {
            System.out.println("Test passed");
        } else {
            System.out.println("Test Failed");
        }

        // Marks the test as FAILED when the values are different.
        Assert.assertEquals(act_title, exp_title);   // TestNG order: (actual, expected)
    }
}
```

> TestNG expects the arguments in the order `assertEquals(actual, expected)`. This is the opposite of JUnit. If the order is reversed, the test still works, but the failure message shows the expected and actual values swapped.

### Types of Assertions

1. Hard Assertions
2. Soft Assertions

### Common Assert Methods

| Method | Passes when |
|---|---|
| `assertEquals(actual, expected)` | Both values are equal. |
| `assertNotEquals(actual, expected)` | Both values are different. |
| `assertTrue(condition)` | The condition is `true`. |
| `assertFalse(condition)` | The condition is `false`. |
| `assertNull(object)` | The object is `null`. |
| `assertNotNull(object)` | The object is not `null`. |
| `fail()` | Never. It always fails the test (used in `else` / `catch` blocks). |

### 1. Hard Assertions

- Class: `org.testng.Assert`. All methods are **static**, so they are called using the class name.
- If a hard assertion fails, the test method stops at that line and the remaining statements are **not executed**.

```java
Assert.assertEquals(123, 123);       // passed
Assert.assertTrue(true);             // passed
Assert.assertFalse(1 == 2);          // passed
Assert.assertNotEquals(123, 123);    // failed
Assert.assertFalse(1 == 1);          // failed
Assert.fail();                       // always failed
```

### 2. Soft Assertions

- Class: `org.testng.asserts.SoftAssert`. The methods are **not static**, so an object is required.
- If a soft assertion fails, the remaining statements are still executed. The failures are collected and reported when `assertAll()` is called.
- `assertAll()` is **mandatory** at the end. Without it, the failures are not reported and the test is marked passed.

```java
@Test
void softAssertions() {

    System.out.println("testing............");

    SoftAssert sa = new SoftAssert();

    sa.assertEquals(1, 2);        // fails, but execution continues

    System.out.println("testing...........");   // still executed

    sa.assertAll();               // mandatory: reports all the collected failures
}
```

### Hard Assertion vs Soft Assertion

| Hard Assertion | Soft Assertion |
|---|---|
| Class `Assert`. | Class `SoftAssert`. |
| Methods are static (no object needed). | Methods are non-static (object needed). |
| Test stops at the first failure. | Test continues after a failure. |
| No extra statement needed. | `assertAll()` is mandatory. |
| Use when the next steps depend on this check (for example login). | Use to verify multiple independent checks in one test (for example all the fields of a page). |

> Apart from these differences, the assertion methods are the same for both.

---

## Dependent Tests

`dependsOnMethods` makes a test method run only if the methods it depends on have **passed**.

```java
public class DependencyMethods {

    @Test(priority = 1)
    void openApp() {
        Assert.assertTrue(true);
    }

    @Test(priority = 2, dependsOnMethods = {"openApp"})
    void login() {
        Assert.assertTrue(true);
    }

    @Test(priority = 3, dependsOnMethods = {"openApp"})
    void search() {
        Assert.assertTrue(false);      // this test fails
    }

    @Test(priority = 4, dependsOnMethods = {"openApp", "search"})
    void advSearch() {
        Assert.assertTrue(true);
    }

    @Test(priority = 5, dependsOnMethods = {"openApp"})
    void logout() {
        Assert.assertTrue(true);
    }
}
```

| Method | Result | Reason |
|---|---|---|
| `openApp` | Passed | |
| `login` | Passed | `openApp` passed. |
| `search` | **Failed** | `assertTrue(false)`. |
| `advSearch` | **Skipped** | It depends on `search`, which failed. |
| `logout` | Passed | It depends only on `openApp`. |

- When a dependency fails, the dependent method is **skipped**, not failed.
- `alwaysRun = true` makes the method run even if its dependency failed: `@Test(dependsOnMethods = "search", alwaysRun = true)`.
- A group can also be a dependency using `dependsOnGroups`.

---

## Grouping

Test methods can be put into one or more groups using the `groups` attribute. The groups are then included or excluded in the XML file.

| Class | Methods | Groups |
|---|---|---|
| `loginTests` | `loginByEmail`, `loginByFacebook`, `loginByTwitter` | sanity |
| `SignUpTest` | `signupByEmail`, `signupByFacebook`, `signupByTwitter` | regression |
| `PaymentTests` | `paymentInRupees`, `PaymentInDoller` | regression, sanity, functional |

```java
public class PaymentTests {

    @Test(priority = 1, groups = {"regression", "sanity", "functional"})
    void paymentInRupees() {
        System.out.println("Payment in inr");
    }

    @Test(priority = 2, groups = {"regression", "sanity", "functional"})
    void PaymentInDoller() {
        System.out.println("Payment in doller");
    }
}
```

**XML file**

```xml
<suite name="groupingsuite">
  <test name="groupingtests">

    <groups>
      <run>
        <include name="functional"/>
        <!-- <include name="regression"/> -->
        <!-- <exclude name="sanity"/> -->
      </run>
    </groups>

    <classes>
      <class name="TestNg.loginTests"/>
      <class name="TestNg.SignUpTest"/>
      <class name="TestNg.PaymentTests"/>
    </classes>

  </test>
</suite>
```

### Which Methods Will Run?

| Requirement | XML setting | Methods executed |
|---|---|---|
| Run all | No `<groups>` tag | All methods of all classes |
| Sanity only | `include sanity` | `loginTests` + `PaymentTests` |
| Regression only | `include regression` | `SignUpTest` + `PaymentTests` |
| Sanity **or** regression | `include sanity` and `include regression` | All three classes |
| Methods belonging to **both** sanity and regression | `include functional` | `PaymentTests` |
| Regression but **not** sanity | `include regression` + `exclude sanity` | `SignUpTest` |

- Multiple `<include>` tags work like **OR**, not AND.
- To run the methods that belong to both groups, create a **common group** (here `functional`) and give it only to those methods.
- `exclude` has higher priority than `include`.
- The `<groups>` tag is written inside `<test>`, before `<classes>`.

---

## Running Tests with XML File

- A group of test cases is called a **test suite**. We can run a group of tests or multiple classes together using an XML file (`testng.xml`).
- The tests are executed in the order the classes are written in the XML file.

```text
Test Suite  ==>  Test Cases  ==>  Test Steps

XML file    ==>  Classes     ==>  Test Methods

<suite>
   |
<test>
   |
<classes>
   |
<class name="package.ClassName">
   |
<methods> (optional)
```

### Creating the XML File

| Way | Steps |
|---|---|
| Automatically | Right-click the project / class > TestNG > **Convert to TestNG**. |
| Manually | Create a new file named `testng.xml` and write the tags. |

**Run:** right-click the XML file > **Run As > TestNG Suite**.

### Basic XML File

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE suite SYSTEM "https://testng.org/testng-1.0.dtd">

<suite name="Suite">
  <test name="Test">
    <classes>
      <class name="TestNg.OrangeHRMtest"/>
      <class name="TestNg.FirstTestCase"/>
    </classes>
  </test>
</suite>
```

### Running Only Selected Methods of a Class

```xml
<classes>
  <class name="TestNg.FirstTestCase">
    <methods>
      <include name="Login"/>
      <exclude name="Logout"/>
    </methods>
  </class>
</classes>
```

### Reports

When the suite is run using the XML file, TestNG generates HTML reports in the **`test-output`** folder (refresh the project to see it). Open `index.html` or `emailable-report.html` in a browser.

---

## Parameterization

Parameterization means running the same test with different data. TestNG provides two ways:

| Way | Used for |
|---|---|
| `@DataProvider` | Data-driven testing (many data sets). |
| `@Parameters` (XML file) | Passing values such as browser name and URL from the XML file (parallel / cross-browser testing). |

### 1. @DataProvider (Data-Driven Testing)

#### Theory

- A `@DataProvider` method returns a two-dimensional `Object[][]` array.
- **Rows** = how many times the test runs. **Columns** = number of parameters of the test method.
- The test method is linked with the provider using `dataProvider = "name"`.

```text
Object[][]  (4 rows x 2 columns)

 Row 0 -->  "user1", "pass1"   --> test runs 1st time
 Row 1 -->  "user2", "pass2"   --> test runs 2nd time
 Row 2 -->  "user3", "pass3"   --> test runs 3rd time
 Row 3 -->  "user4", "pass4"   --> test runs 4th time
```

#### Syntax

```java
@DataProvider(name = "dp")
Object[][] loginData() {

    Object[][] data = {
            {"user1", "pass1"},
            {"user2", "pass2"}
    };
    return data;
}

@Test(dataProvider = "dp")
void testLogin(String username, String password) {
    // test runs once for every row
}
```

#### Example

```java
public class DataProviderDemo {

    WebDriver driver;

    @BeforeClass
    void setup() {
        driver = new ChromeDriver();
        driver.manage().timeouts().implicitlyWait(Duration.ofSeconds(10));
        driver.manage().window().maximize();
    }

    @Test(dataProvider = "dp")
    void testLogin(String username, String pass) {

        driver.get("https://github.com/");

        driver.findElement(By.linkText("Sign in")).click();
        driver.findElement(By.xpath("//input[@id='login_field']")).sendKeys(username);
        driver.findElement(By.xpath("//input[@id='password']")).sendKeys(pass);
        driver.findElement(By.xpath("//input[@value='Sign in']")).click();

        // findElements() returns an empty list (no exception) when the element is not found
        boolean status = driver.findElements(By.xpath("//span[text()='Dashboard']")).size() > 0;

        if (status) {
            // successful login: sign out so that the next data set starts from a clean state
            driver.findElement(By.xpath("//div[@class='position-relative header-wrapper js-header-wrapper ']//img[1]")).click();
            driver.findElement(By.xpath("//span[text()='Sign out']")).click();
            Assert.assertTrue(true);
        } else {
            Assert.fail();
        }
    }

    @AfterClass
    void teardown() {
        driver.quit();
    }

    @DataProvider(name = "dp")
    Object[][] loginData() {

        Object[][] data = {
                {"user1", "pass1"},
                {"user2", "pass2"},
                {"user3", "pass3"},
                {"user4", "pass4"}
        };
        return data;
    }
}
```

> The test method `testLogin` runs **4 times**, once for every row of the data.

#### Important Points

- If `name` is not given, the **method name** of the provider is used as the data provider name.
- If the `@DataProvider` is in a different class, use `dataProviderClass = ClassName.class` in `@Test`, and the provider method must be `static`.
- `@DataProvider(parallel = true)` runs the data sets in parallel.
- The data can also be read from Excel or a database inside the provider method (using Apache POI).

### 2. @Parameters (XML File)

#### Theory

- Values are written in the XML file using the `<parameter>` tag and received in the method using `@Parameters`.
- This is used to pass the **browser name**, **URL**, environment, etc. from the XML file, so the same test can run on different browsers without changing the code.
- Values are written as text and TestNG converts them to the method parameter type (`String`, `int`, `boolean`...).

#### Steps

1. Create the test case.
2. Create the XML file to run the test case.
3. Pass the browser name (and URL) as a parameter from the XML file to the `setup()` method.
4. Execute the test case on Chrome, Edge and Firefox.

#### Syntax

```java
@Parameters({"browser"})
@BeforeClass
void setup(String br) { }
```

```xml
<parameter name="browser" value="chrome"/>
```

#### Example

```java
public class ParamTest {

    WebDriver driver;

    @Parameters({"browser"})
    @BeforeClass
    void setup(String br) throws InterruptedException {

        switch (br.toLowerCase()) {
            case "chrome":  driver = new ChromeDriver();  break;
            case "edge":    driver = new EdgeDriver();    break;
            case "firefox": driver = new FirefoxDriver(); break;
            default: System.out.println("invalid browser"); return;
        }

        driver.manage().timeouts().implicitlyWait(Duration.ofSeconds(10));
        driver.get("https://opensource-demo.orangehrmlive.com/web/index.php/auth/login");
        driver.manage().window().maximize();
    }

    @Test(priority = 1)
    void testLogo() {
        boolean status = driver.findElement(By.xpath("//img[@alt='company-branding']")).isDisplayed();
        Assert.assertEquals(status, true);
    }

    @Test(priority = 2)
    void testTitle() {
        Assert.assertEquals(driver.getTitle(), "OrangeHRM");
    }

    @Test(priority = 3)
    void testUrl() {
        Assert.assertEquals(driver.getCurrentUrl(),
                "https://opensource-demo.orangehrmlive.com/web/index.php/auth/login");
    }

    @AfterClass
    void tearDown() {
        driver.quit();
    }
}
```

**XML file (serial execution: one browser after another)**

```xml
<suite name="Suite">

  <test name="chrome">
    <parameter name="browser" value="chrome"/>
    <classes>
      <class name="Day45.ParamTest"/>
    </classes>
  </test>

  <test name="edge">
    <parameter name="browser" value="edge"/>
    <classes>
      <class name="Day45.ParamTest"/>
    </classes>
  </test>

</suite>
```

#### Important Points

- The parameter name in `@Parameters` must match the `name` in the XML file.
- The number of names in `@Parameters` must match the number of method parameters.
- A `<parameter>` can be written at `<suite>` level (available to all tests) or `<test>` level. The `<test>` level value overrides the `<suite>` level value.
- `@Optional("chrome")` gives a default value when the parameter is not present in the XML file.

### @Parameters vs @DataProvider

| @Parameters | @DataProvider |
|---|---|
| Data comes from the **XML file**. | Data comes from a **Java method** (can read Excel, database, etc.). |
| Suitable for a few values (browser, URL, environment). | Suitable for many data sets. |
| Test runs **once per `<test>`**. | Test runs **once per data row**. |
| Values are written as text in the XML. | Can pass any type of object. |
| Used for cross-browser and parallel testing. | Used for data-driven testing. |

---

## Parallel Testing

### Theory

- **Serial execution:** the tests run one after another. The next test starts only after the previous one finishes.
- **Parallel execution:** multiple tests run at the same time in different threads.
- It is configured in the XML file using the `parallel` and `thread-count` attributes of the `<suite>` tag.

```text
Serial   :  chrome --------> edge --------> firefox        (total time = 3 units)

Parallel :  chrome -------->
            edge   -------->                               (total time = 1 unit)
            firefox------->
```

### `parallel` Attribute Values

| Value | What runs in parallel |
|---|---|
| `tests` | Every `<test>` tag runs in a separate thread. |
| `classes` | Every class runs in a separate thread. |
| `methods` | Every `@Test` method runs in a separate thread. |
| `instances` | Every instance (object) of a class runs in a separate thread. |

### What is Thread Count?

`thread-count` is the **maximum number of threads** TestNG can use at the same time for parallel execution. The default value is **5**.

| Example | What happens |
|---|---|
| 3 `<test>` tags and `thread-count="3"` | All 3 tests run at the same time. |
| 3 `<test>` tags and `thread-count="2"` | 2 tests run at a time. The third one waits for a free thread. |

### XML File (Parallel Execution)

```xml
<suite name="Suite" parallel="tests" thread-count="3">

  <test name="edge">
    <parameter name="browser" value="edge"/>
    <classes>
      <class name="Day45.ParamTest"/>
    </classes>
  </test>

  <test name="chrome">
    <parameter name="browser" value="chrome"/>
    <classes>
      <class name="Day45.ParamTest"/>
    </classes>
  </test>

  <test name="firefox">
    <parameter name="browser" value="firefox"/>
    <classes>
      <class name="Day45.ParamTest"/>
    </classes>
  </test>

</suite>
```

> Without the `parallel` attribute, the same file runs the 3 tests one after another (serial execution).

### Advantages and Disadvantages

| Advantages | Disadvantages |
|---|---|
| Saves execution time. | Needs more system resources (CPU, memory). |
| Same test can run on multiple browsers at the same time. | The code must be **thread-safe**. A shared (`static`) `WebDriver` causes the threads to interfere with each other. |
| Suitable for large regression suites. | Failures are harder to debug. |
| Better use of the CI/CD pipeline time. | Tests that share data or depend on each other can fail randomly. |

### When to Use Parallel and Serial Testing

| Parallel testing is required when | Serial testing is required when |
|---|---|
| The tests are independent of each other. | The tests depend on each other (one test uses the result of another). |
| The same test must run on multiple browsers. | The tests use the same data / same user account. |
| The regression suite is large and time is limited. | The machine has limited resources. |
| | Debugging a failure. |

---

## TestNG Listeners

### Theory

- A listener is a class that **listens to the events** of test execution (test start, pass, fail, skip, finish) and performs an action when the event happens.
- Selenium has no reporting mechanism. TestNG generates default reports, but they are simple. For better reports we use third-party libraries such as **Extent Reports**, and listeners are used to connect them with the test execution.

### Purpose of Listener Class

- Log the test start, pass, fail and skip events.
- Take a **screenshot** when a test fails.
- Generate custom reports (Extent Reports).
- Perform post actions after the test (for example sending an email, closing resources).

### Steps

1. Create the test case.
2. Create the listener class.
3. Create the XML file and include both the test class and the listener class.

### 2 Ways to Create a Listener Class

| Way | Syntax |
|---|---|
| Method 1 | `class MyListener implements ITestListener { }` |
| Method 2 | `class MyListener extends TestListenerAdapter { }` |

### Methods of ITestListener

| Method | Called when |
|---|---|
| `onStart(ITestContext context)` | Before the first test of the `<test>` tag starts. |
| `onTestStart(ITestResult result)` | A test method starts. |
| `onTestSuccess(ITestResult result)` | A test method passes. |
| `onTestFailure(ITestResult result)` | A test method fails. |
| `onTestSkipped(ITestResult result)` | A test method is skipped. |
| `onTestFailedButWithinSuccessPercentage(ITestResult result)` | A test fails but is within the success percentage. |
| `onFinish(ITestContext context)` | After all the tests of the `<test>` tag are finished. |

> In TestNG 7 and above, all the methods of `ITestListener` have default (empty) implementations, so only the required methods need to be overridden.

> `ITestResult` gives the details of a test, for example `result.getName()` returns the test method name. `onStart()` and `onFinish()` run once per `<test>` tag. For suite-level events use `ISuiteListener`.

### Listener Class Example

```java
public class MyListener implements ITestListener {

    public void onStart(ITestContext context) {
        System.out.println("Test Execution is started..........");
    }

    public void onTestStart(ITestResult result) {
        System.out.println("Test Started.............");
    }

    public void onTestSuccess(ITestResult result) {
        System.out.println("test passed............");
    }

    public void onTestFailure(ITestResult result) {
        System.out.println("test failed...........");
    }

    public void onTestSkipped(ITestResult result) {
        System.out.println("test skipped.......");
    }

    public void onFinish(ITestContext context) {
        System.out.println("Test Execution is finished...........");
    }
}
```

### Registering the Listener

**1. Using the XML file**

```xml
<suite name="Suite">

  <listeners>
    <listener class-name="Day46.MyListener"/>
  </listeners>

  <test name="Test">
    <classes>
      <class name="Day46.OrangeHRM"/>
    </classes>
  </test>

</suite>
```

**2. Using the `@Listeners` annotation on the test class**

```java
@Listeners(Day46.MyListener.class)
public class OrangeHRM {
    // test methods
}
```

### Output (for a class with 4 passed tests)

```text
Test Execution is started..........
Test Started.............
test passed............
Test Started.............
test passed............
Test Started.............
test passed............
Test Started.............
test passed............
Test Execution is finished...........
```

### What if We Create Multiple Listener Classes?

All the listener classes registered in the XML file (or with `@Listeners`) are called for every event. This is how, for example, one listener can handle screenshots and another one the reporting.

> Next: `ExtentReportManager` (a listener class that generates Extent Reports) is built using this concept.

---

# Page Object Model (POM)

- [Theory](#1-theory-1)
- [Without Using PageFactory](#2-without-using-pagefactory)
- [Using PageFactory](#3-using-pagefactory)
- [Test Class](#4-test-class)
- [Important Points](#5-important-points)

---

## 1. Theory

- Page Object Model is a **design pattern** used to create the automation framework.
- Every web page of the application gets its **own Java class** (page object class). The class contains the **locators** and the **action methods** of that page.
- The **test class** contains only the test steps, validations and calls to the page object methods. It has no locators.

```text
 Test Class  (LoginTest)        --> test steps + validations (assertions)
      |
      v
 Page Class  (LoginPage)        --> locators + action methods
      |
      v
 Selenium WebDriver  --------->  Browser / Application
```

| Without POM | With POM |
|---|---|
| Locators and test code are written in the same method. | Locators are in the page class, test code is in the test class. |
| The same locator is repeated in many test cases. | The locator is written once and reused. |
| If a locator changes, every test case has to be changed. | If a locator changes, only the page class has to be changed. |
| Hard to read and maintain. | Easy to read and maintain. |

### Advantages

- Reusability of code.
- Easy maintenance (a UI change affects only one place).
- Better readability.
- Less code duplication.

### 2 Approaches to Create Page Object Classes

1. Without using PageFactory
2. Using PageFactory

### Structure of a Page Class

| Part | Purpose |
|---|---|
| Constructor | Receives the `WebDriver` object from the test class. |
| Locators | Identify the elements of the page. |
| Action methods | Perform the actions on the page (type, click, etc.). |

### By vs WebElement

```java
// WebElement: the element is searched immediately
WebElement usertxt = driver.findElement(By.xpath("//input[@placeholder='Username']"));

// By: only stores the locator. The element is searched later, when it is used
By usertxt_loc = By.xpath("//input[@placeholder='Username']");
driver.findElement(usertxt_loc).sendKeys("xyz");
```

---

## 2. Without Using PageFactory

The locators are stored as `By` objects and the elements are located inside the action methods using `driver.findElement()`.

```java
public class LoginPage {

    WebDriver driver;

    // Constructor
    public LoginPage(WebDriver driver) {
        this.driver = driver;
    }

    // Locators
    By txt_username_loc = By.xpath("//input[@placeholder='Username']");
    By txt_password_loc = By.xpath("//input[@placeholder='Password']");
    By btn_login_loc    = By.xpath("//button[normalize-space()='Login']");

    // Action Methods
    public void setUserName(String user) {
        driver.findElement(txt_username_loc).sendKeys(user);
    }

    public void setPassword(String pwd) {
        driver.findElement(txt_password_loc).sendKeys(pwd);
    }

    public void clickLogin() {
        driver.findElement(btn_login_loc).click();
    }
}
```

---

## 3. Using PageFactory

PageFactory is a class of Selenium (`org.openqa.selenium.support.PageFactory`) that creates the `WebElement` objects of a page class using the `@FindBy` annotation.

```java
public class LoginPage2 {

    WebDriver driver;

    // Constructor
    public LoginPage2(WebDriver driver) {
        this.driver = driver;
        PageFactory.initElements(driver, this);   // MANDATORY: initializes all the @FindBy elements
    }

    // Locators
    @FindBy(xpath = "//input[@placeholder='Username']")
    WebElement txt_username;

    @FindBy(xpath = "//input[@placeholder='Password']")
    WebElement txt_password;

    @FindBy(xpath = "//button[normalize-space()='Login']")
    WebElement btn_login;

    // Another way to locate elements
    // @FindBy(how = How.XPATH, using = "//button[normalize-space()='Login']")
    // WebElement btn_login;

    // Multiple elements: use a List of WebElement
    @FindBy(tagName = "a")
    List<WebElement> links;

    // Action Methods
    public void setUserName(String user) {
        txt_username.sendKeys(user);
    }

    public void setPassword(String pwd) {
        txt_password.sendKeys(pwd);
    }

    public void clickLogin() {
        btn_login.click();
    }
}
```

### Without PageFactory vs With PageFactory

| Without PageFactory | With PageFactory |
|---|---|
| Locators are `By` objects. | Locators are `@FindBy` + `WebElement`. |
| `driver.findElement(locator)` is written in every action method. | The element is used directly (`txt_username.sendKeys()`). |
| No initialization needed. | `PageFactory.initElements(driver, this)` is mandatory. |
| Multiple elements: `driver.findElements(locator)`. | Multiple elements: `@FindBy` with `List<WebElement>`. |

---

## 4. Test Class

The test class creates the object of the page class, passes the `driver` and calls the action methods. The validation (assertion) is written in the test class.

```java
public class LoginTest {

    WebDriver driver;

    @BeforeClass
    void setup() {
        driver = new ChromeDriver();
        driver.manage().timeouts().implicitlyWait(Duration.ofSeconds(10));
        driver.get("https://opensource-demo.orangehrmlive.com/web/index.php/auth/login");
        driver.manage().window().maximize();
    }

    @Test
    void testLogin() {

        LoginPage2 lp = new LoginPage2(driver);   // object of the page class

        lp.setUserName("Admin");
        lp.setPassword("admin123");
        lp.clickLogin();

        Assert.assertEquals(driver.getTitle(), "OrangeHRM");
    }

    @AfterClass
    void tearDown() {
        driver.quit();
    }
}
```

---

## 5. Important Points

- Keep the page classes and the test classes in **separate packages** (for example `pageObjects` and `testCases`).
- The page class constructor and the action methods should be `public` when the test class is in a different package.
- One page = one class. Keep the locators in the page class only.
- The page class contains the actions. The **assertions are written in the test class**.
- With PageFactory, the elements are located when they are used (lazy lookup). `@CacheLookup` can be added to cache an element, but it can cause `StaleElementReferenceException` if the page refreshes.
- Use the correct locator for every method (for example `setUserName()` must use the **username** element, not the password element).





