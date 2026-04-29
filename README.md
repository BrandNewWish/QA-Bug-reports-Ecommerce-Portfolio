## Overview

This project contains manual QA bug reports created during testing of an e-commerce web application similar to an online shopping platform.

The focus of this project is to demonstrate practical manual testing skills, including identifying, documenting, and reporting functional and UI defects.

The repository includes structured bug reports covering key e-commerce features such as:
- Shopping cart functionality
- User authentication
- Product browsing and interaction
- Basic UI and usability issues

## Bug Report 1

## Title
Cart quantity cannot be updated to a value greater than 2

---

## Environment
- OS: Windows 11 (26200.8037)  
- Browser: Google Chrome 145.0.7632.119  
- Application: https://academybugs.com (Find Bugs page)

---

## Preconditions
- User is on the product listing page  
- At least one product is available to add to cart  

---

## Test Data
N/A

---

## Description
When a user adds a product to the cart and attempts to update the quantity to a value greater than 2, the cart does not reflect the updated value correctly after clicking “Update”.

---

## Steps to Reproduce
1. Select any product  
2. Add product to cart  
3. Open shopping cart  
4. Change quantity to a value greater than 2 (e.g. 3 or 5)  
5. Click **Update**

---

## Actual Result
The cart quantity is not updated correctly when a value greater than 2 is entered.

---

## Expected Result
The cart quantity should update correctly to the value entered by the user.

---

## Severity
High

---

## Priority
High

---

## Repeatability
Always reproducible


## Bug Report 2

## Title
Price filter does not update product list after navigating from a product page

---

## Environment
- OS: Windows 11 (26200.8037)  
- Browser: Google Chrome 145.0.7632.119  
- Application: https://academybugs.com (Find Bugs page)

---

## Preconditions
- User is on the e-commerce website  
- At least one product is available in the catalog  

---

## Test Data
N/A

---

## Description
When the user navigates to a product page and then returns to use the “Filter by Price” option from the right-side menu, the filter does not update the product list. The page reloads, but no filtering is applied.

However, when the filter is accessed directly from the store menu, it works correctly.

---

## Steps to Reproduce
1. Open any product from the product list  
2. Navigate back or remain in product context  
3. Locate the **“Filter by Price”** section in the right-side menu  
4. Select any price range  
5. Observe page behavior  

---

## Actual Result
The page reloads, but the product list is not filtered according to the selected price range.

---

## Expected Result
The product list should be filtered based on the selected price range regardless of navigation path.

---

## Severity
Medium

---

## Priority
Medium

---

## Repeatability
Always reproducible

## Bug Report 3

## Title
Product image does not properly fill container on product hover (Find Bugs page)

---

## Environment
- OS: Windows 11 (26200.8037)  
- Browser: Google Chrome 145.0.7632.119  
- Application: https://academybugs.com (Find Bugs page)

---

## Preconditions
- User has access to the Academy Bugs demo website  
- Browser is opened on desktop view  

---

## Test Data
Product: Dark Grey Jeans

---

## Description
When hovering over the “Dark Grey Jeans” product on the Find Bugs page, the product image does not properly fit the container. White space is visible on the right and bottom edges of the image.

The issue is not present when accessing the product via other navigation paths.

---

## Steps to Reproduce
1. Open https://academybugs.com  
2. Click **Find Bugs** in the navigation menu  
3. Locate **Dark Grey Jeans** product  
4. Hover over the product image  

---

## Actual Result
The product image does not fill the container completely and displays white space on the right and bottom sides.

---

## Expected Result
The product image should fully fill the container without visible empty space or layout inconsistencies.

---

## Severity
Cosmetic

---

## Priority
Low

---

## Repeatability
Always reproducible

## Bug Report 4

## Title
Typo in "Return to Store" button label after clearing the cart

---

## Environment
- OS: Windows 11 (26200.8037)  
- Browser: Google Chrome 145.0.7632.119  
- Application: https://academybugs.com (Find Bugs page)

---

## Preconditions
- User is on the Academy Bugs e-commerce website  
- A product can be added to the cart  

---

## Test Data
N/A

---

## Description
After clearing the shopping cart, the “Return to Store” button displays a formatting issue in its label. An extra space appears before the last letter of the text.

---

## Steps to Reproduce
1. Open any product  
2. Add product to cart  
3. Open the cart  
4. Clear the cart  
5. Observe the **“Return to Store”** button label  

---

## Actual Result
The button label contains an extra space before the last letter (e.g., formatting inconsistency in text display).

---

## Expected Result
The button label should display exactly:  
**“Return to Store”** without any extra spaces or formatting issues.

---

## Severity
Cosmetic

---

## Priority
Low

---

## Repeatability
Always reproducible

## Bug Report 5

## Title
Page becomes unresponsive after changing currency from “Select a currency” menu

---

## Environment
- OS: Windows 11 (26200.8037)  
- Browser: Google Chrome 145.0.7632.119  
- Application: https://academybugs.com (Find Bugs page)

---

## Preconditions
- User is on the Academy Bugs e-commerce website  
- At least one product page is opened  

---

## Test Data
N/A

---

## Description
When a user opens a product page and changes the currency using the “Select a currency” dropdown in the top-right corner, the page becomes unresponsive and freezes. The UI stops reacting to further user actions.

---

## Steps to Reproduce
1. Open any product page  
2. Locate the **“Select a currency”** dropdown (top-right corner)  
3. Select a different currency  
4. Observe page behavior  

---

## Actual Result
The page freezes and becomes unresponsive after selecting a different currency.

---

## Expected Result
The currency should update correctly, and the page should remain fully interactive.

---

## Severity
Critical

---

## Priority
High

---

## Repeatability
Always reproducible

## Bug Report 6

## Title
Page becomes unresponsive when changing number of displayed results

---

## Environment
- OS: Windows 11 (26200.8037)  
- Browser: Google Chrome 145.0.7632.119  
- Application: https://academybugs.com (Find Bugs page)

---

## Preconditions
- User is on the Academy Bugs e-commerce website  
- Product listing page is visible  

---

## Test Data
N/A

---

## Description
When the user attempts to change the number of displayed products using the results selector in the top-left corner, the page becomes unresponsive and freezes. User interaction is blocked after selecting a value.

---

## Steps to Reproduce

### Method 1
1. Locate the results selector (top-left corner)  
2. Select any number of results  

---

### Method 2
1. Open any product  
2. Click **“All Items”** in the bottom-right corner  
3. Return to the product listing page  
4. Use the results selector (top-left corner)  
5. Select any number of results  

---

## Actual Result
The page becomes unresponsive and freezes after changing the number of displayed results.

---

## Expected Result
The product list should update correctly according to the selected number of results, and the page should remain interactive.

---

## Severity
Critical

---

## Priority
High

---

## Repeatability
Always reproducible

## Bug Report 7

## Title
Page becomes unresponsive after submitting a comment under a product

---

## Environment
- OS: Windows 11 (26200.8037)  
- Browser: Google Chrome 145.0.7632.119  
- Application: https://academybugs.com (Find Bugs page)

---

## Preconditions
- User is on the Academy Bugs e-commerce website  
- Any product page is opened  
- “Leave a Reply” section is visible  

---

## Test Data
- Comment: Any valid text  
- Name: Any valid name  
- Email: Any valid email format  

---

## Description
When a user submits a comment under a product using the “Leave a Reply” form, the page becomes unresponsive after clicking the “Post Comment” button. The system does not respond to further actions.

---

## Steps to Reproduce
1. Open any product page  
2. Scroll to the **“Leave a Reply”** section  
3. Enter a comment  
4. Enter name  
5. Enter email  
6. Click **“Post Comment”**  

---

## Actual Result
The page freezes and becomes unresponsive after submitting the comment.

---

## Expected Result
The comment should be successfully posted and displayed under the product without affecting page responsiveness.

---

## Severity
Critical

---

## Priority
High

---

## Repeatability
Always reproducible
