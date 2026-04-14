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

- **Scenario 1: Checking/Saving Account application submitted**  
  Click a CJ Link, proceed with submitting an application to open a new account. 

- **Scenario 2: Credit Card application submitted**  
  Click a CJ Link, proceed with submitting an application to open a new credit card.

- **Scenario 3: Offline approval for pending application**  
  If the above two scenarios have pending applications status, we will need to test how pending applications that are approved are validated. 

</Accordion>

<Accordion title="Network Services" icon="fa-globe">
- **Scenario 1: Checking/Saving Account application submitted**  
  Click a CJ Link, proceed with submitting an application to open a new account. 

- **Scenario 2: Credit Card application submitted**  
  Click a CJ Link, proceed with submitting an application to open a new credit card.

- **Scenario 3: Offline approval for pending application**  
  If the above two scenarios have pending applications status, we will need to test how pending applications that are approved are validated. 
</Accordion>

<br />

> The scenarios on this page represent commonly tested situations for each vertical. They are not exhaustive —your account may have additional action trackers, custom parameters, or program-specific requirements that require further testing. Contact your CJ Integration Engineer for a complete list of scenarios specific to your account setup.
