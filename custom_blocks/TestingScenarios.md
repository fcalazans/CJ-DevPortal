---
name: TestingScenarios
---
<Accordion title="Retail" icon="fa-shopping-cart">

- **Scenario 1: No Discount Test**  
  Click a CJ Link, proceed with a purchase and do not apply any discount code at checkout.

- **Scenario 2: Whole Order Discount Test**  
  Click a CJ Link, proceed with a purchase and apply a whole-order discount code at checkout.

- **Scenario 3: Item Level Discount Test**  
  Click a CJ Link, proceed with a purchase and apply an item-specific discount code at checkout.

- **Scenario 4: Combination Discount Test**  
  Click a CJ Link and apply both an item-level and whole-order discount discount code at checkout.

All tests should include 2 products minimum, with one product having a quantity of 2. Please send a screenshot of the order confirmation page that includes order Id, product prices, discounts, and taxes. 
</Accordion>

<Accordion title="Travel" icon="fa-plane">

- **Initial Reservation Purchase Test**  
  Click a CJ Link and proceed with a standard purchase of hotel/flight reservation.

  If you are utilizing our Open Ended Lifecycle Solution, we will need to test
  - **Accepted**   
  The initial reservation is completed and the initial transaction updates from pending to accepted.

  - **Declined**  
  The initial reservation is cancelled and the initial transaction updates from pending to declined.

</Accordion>

<Accordion title="Finance" icon="fa-credit-card">

- **Scenario 1: Standard Application Submission**  
  Click a CJ link and submit a credit card application with all required fields completed.

- **Scenario 2: Pre-Qualified Application**  
  Click a CJ link, complete a pre-qualification check, then proceed to full application submission.

- **Scenario 3: Card Approval**  
  Click a CJ link and submit an application that results in instant approval (validates approval-based commissioning if applicable).
  
- **Scenario 4: Checking Account Opening**  
  Click a CJ link and open a new checking account with initial deposit.
  
- **Scenario 5: Savings Account Opening**  
  Click a CJ link and open a savings or high-yield savings account.
</Accordion>

<Accordion title="Network Services" icon="fa-globe">
- **Scenario 1: Basic Signup**  
  Click a CJ link and complete a new internet/mobile plan signup with standard pricing.

- **Scenario 2: Promotional Rate Signup**  
  Click a CJ link and complete a signup using a promotional offer or discounted first-month rate.

- **Scenario 3: Bundle Signup**  
  Click a CJ link and sign up for a bundled package (e.g., internet + TV + phone).
  
- **Scenario 4: Plan Upgrade**  
  Click a CJ link as an existing customer and upgrade to a higher-tier plan (e.g., faster internet speed, more data).



</Accordion>

<br />

> The scenarios on this page represent commonly tested situations for each vertical. They are not exhaustive —your account may have additional action trackers, custom parameters, or program-specific requirements that require further testing. Contact your CJ Integration Engineer for a complete list of scenarios specific to your account setup.


<br />

> The scenarios on this page represent commonly tested situations for each vertical. They are not exhaustive —your account may have additional action trackers, custom parameters, or program-specific requirements that require further testing. Contact your CJ Integration Engineer for a complete list of scenarios specific to your account setup.
