# 2019 Roadmap for Vue-Nuggets

### Issues ☠️
Accept issues from the community and self-identify issues and fix them quickly! 🏃 
All issues are tracked here - https://github.com/Shreerang/Vue-Nuggets/issues

### Enhancements 🚧 
Accept enhancement requests from the community and self-identify enhancements and work on them! 👨‍💻
All enhancements are tracked here - https://github.com/Shreerang/Vue-Nuggets/issues

### New components 💡
Keep identifying new components in the e-commerce sphere! Following are the planned components for 2019.
1. Layout switcher
2. Image carousel
3. Modals
4. Infinite Scroll
5. 🚨Accordion for PDP

    > I have started working on this component. This component will be truly dynamic, so as to even create an accordion with different content structure in each fold.

    > ⌛The component is built and available for testing in the Nuggets [Demo Code base](https://github.com/Shreerang/Vue-Nuggets-Demo). A live demo 🍿is available [here](https://ecommerce-vue-nuggets.herokuapp.com/)
6. 🚨**~~Shop our brands for multi brand sites~~**

    > I started working on the Shop Our Brands component and like Footer realized that it is just an implementation of the Grid component. I will include this in the examples. A separate component is not required.
7. 🚨**~~Footer~~**

    > I started working on the Footer as a component but then soon realized that it is mostly a Grid always. Be it a  single line footer or a multi-column footer, it can be very easily implemented using the Grid component. The footer seen on the demo site is created using the Grid component and I will include more examples of footers on the demo site.

8. Single fixed column and single scrollable column (Use cases: PDP for Desktop or Bag page or Order Details)
9. 👨‍💻**Credit card detection**

    > I have started developing the credit card component. Some of the things I have planned on including.

    >   1. **Credit Card Field**
    >       - Determine the maxLength of the field based on the credit card type
    >       - Based on the credit card number show the icon of the payment provider.
    >       - I am currently including a regex for Visa, Discover, Amex, Diner's, MasterCard and JCB. However, I want to make this component truly global and configurable. So what are the other credit card companies that need to be covered? 🤔
    >       - There also needs to be provision for a custom credit card like a Store Card (e.g. Amazon, Gap Brands, Macy's, William-Sonoma, etc.) number regex and also a icon for that. Is there a regex to identify these store credit cards? I have posted a question on [StackOverflow](https://stackoverflow.com/questions/54453683/regex-to-identify-store-credit-card-numbers) asking the same.
    >   2. **CVV Field**
    >       - Determine the length of the filed based on the type of card.
    >       - If a custom brand credit card is an option then they sometimes do not have a CVV field at all.
    >   3. **Name on card filed**
    >       - This field will be optional. A lot of sites don't ask for this! Some do. 🤷
    >   4. **Masking the inputs**
    >       - I want to have all of the 4 credit card input fields to be masked. Users are less prone to making a mistake filling in the information based on this [article](https://baymard.com/checkout-usability/credit-card-patterns)

10. Checkout with PayPal button (https://developer.paypal.com/docs/checkout/)

### Unit Testing 🔬
Bring unit test coverage to as close as **100%**

### NPM Package 📦
~~Publish the library as a NPM package. Currently don't know how 😢~~

Library is now available as a [NPM Package](https://www.npmjs.com/package/ecommerce-ui-nuggets)

### Incorporate Storybook 📖
This is currently work in progress. Storybook components can be viewed [here](https://shreerang.github.io/Vue-Nuggets). The Vue integration for Storybook does not seem to be great, at least with their current version. Props are not working as expected. Addons are not working as expected. Have filed a [Github issue](https://github.com/storybooks/storybook/issues/5211) with Storybook

### Create demo page(s) 🎆
Demo [Github Repo][(https://github.com/Shreerang/Vue-Nuggets-Demo) is now in place.

All demos are currently hosted on the [Heroku site](https://ecommerce-vue-nuggets.herokuapp.com). I also wish to include more real time demos like:
1. Search/ Browse page
2. PDP page
3. Quantity Selector with inline warnings
4. ...

### Get some level of adoption 💝
It would be great, if somebody uses these components in production 🥇Create a "used-by" section. Hope to see it fill up 🤞😄

### Get possible sponsor(s)/ Set up Kofi ☕️
~~Working on this library is taking up time. Should I set up at least a Kofi, if not Patreon? 🤔~~

Set up my [Ko-fi page](https://ko-fi.com/shreerangp) ☕️❤️