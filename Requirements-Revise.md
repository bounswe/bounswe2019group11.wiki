# Requirements
## Glossary
**Article:** A piece of writing on a specific subject on the traders platform that users write.

**Basic user:** A person who is registered to the system and can access the basic functionalities.

**Buy Order:** An order to a broker to purchase a specific quantity of a trading equipment in specific price.

**Event:** An economic event that is significant.

**Investment:** Trading equipment that the users have.

**Guest:** A person who is not signed-in.

**Moving average:** a succession of averages derived from successive segments of a series of values.

**Portfolio:** A collection of trading equipment that user puts together to follow.

**Prediction Success Rate:** The ratio of prediction success that can be seen in the user profile.

**Profit/Loss:** the difference between the amount earned and the amount spent in buying, operating, or producing any trading equipment.

**Recommendation System:** An information filtering system that uses a collaborative filtering to present information on items and products that are likely to be of interest to the user.

**Semantic search:** A data searching technique in a which a search query aims to not only find keywords, but to determine the intent and contextual meaning of the the words a person is using for search.

**Sign up:** the action of enrolling for the system.

**System :** The entire application with every feature, for both web and Android.

**Trader:** A person who is register to the system and can access all functionalities.

**Trading equipment:** Indices, stocks, ETFs, commodities, currencies, funds, bonds and cryptocurrencies.

**Trader platform:** Software provided by a stock broker in order to buy and sell shares in the stock market.

**Username:**  A unique name of identification used by a registered user.



## 1. Functional Requirements

### 1.1 User Requirements

#### 1.1.1 General Requirements

- Users shall sign up to the platform providing necessary information, i.e. name, surname, e-mail address and location.
- Users shall provide their location information via Google Maps.
- Users shall validate their e-mail addresses.
- Users shall have a **Profit/Loss** section which is private to the user.
- Users shall follow and trade equipments such as indices, stocks, ETFs, commodities, currencies, funds, bonds and cryptocurrencies.
- Users shall have at least one portfolio.
- Users shall share their portfolio in their profile page and follow other the shared portfolio. 
- Users shall rename their portfolio. 
- Users shall have **Events** section.
- User profiles shall be either public or private to the other users.
- User with the private profile should be followed to see contents in a private user profile.

##### 1.1.1.1 Basic Users

- Basic users shall see their profit/loss amount in terms of the currency they choose by manually entering their investments.

#### 1.1.1.2 Traders

- Traders are required to provide also an ID number and an IBAN while signing up.
- Traders shall see their profit/loss amount in terms of the currency they choose by both manually entering their investments and using the investments they made in the Traders Platform.
- Traders will be able to trade equipments.
- Traders shall have a **My Investments** section.

### 1.1.2 Guest Requirements

- Non of the above requirements apply.
- Guests are restricted to view the prices of a trading equipment and user comments on trading equipments.

### 1.2 System Requirements

#### 1.2.1 Trading Requirements

- Traders shall be able to trade indices, stocks, ETFs, commodities, currencies, funds, bonds, and cryptocurrencies.
- Traders shall be able to comment on trading equipment.

#### 1.2.2 Article Requirements

- Users shall be able to share their ideas as articles.
- Users shall be able to comment on the articles.
- Users shall be able to rate the articles.

#### 1.2.3 Alert Requirements

- Users shall be able to set alerts for trading equipment.
- System shall be able to notify the users in accordance to their alerts.

#### 1.2.4 Prediction Requirements

- System shall be able to make predictions about the trading equipment.
- Users shall be able to make predictions about the trading equipment

#### 1.2.5 Searching Requirements

- Users shall be able to search other users.
- Users shall be able to search trading equipment.
- System shall consider all the information available in user profiles and trading equipment.
- Users shall be able to search other users by location.
- System shall allow semantic search. System shall also display the users, trading equipment and articles that have semantic relationship with the searching tags in the search results.

### 1.3 Trade Equipment Requirements
- Trade equipment shall be indices, stocks, ETFs, commodities, currencies, funds, bonds, and cryptocurrencies.
- Trade equipment should have some functionalities such as the previous close, the percentage change with the previous close, amount change with the previous close, day’s range, and moving averages.

### 1.4 Events Requirements
- Events shall have different significance levels. (e.g., one star, two stars, three stars)
- Events should be filtered by significance levels and country base.

### 1.5 Investments Requirements
- Investments should be any trading equipment.
- Investments should be private.
- Investments should contain some functionalities such as buy/sell order for a specified rate, set a stop/loss limit.

### 1.6 Recommendation Requirements
- Recommendation should recommend articles or trading equipment to the users based on their histories

## 2. Nonfunctional Requirements

### 2.1 Accessibility and Availability

#### 2.1.1 The system should work on any web browsers. [Browsers](https://www.sitepoint.com/browsers-website-support/)
#### 2.1.2 The system should be available %99 of the time.
#### 2.1.3 If a failure happens, system should be back up within 2 hours.[Web Disaster Recovery Plan](https://siftware.com/web-application-disaster-recovery/)
#### 2.1.4 The application shall be provided for both web and mobile platforms.

### 2.2 Performance and Response Time

#### 2.2.1 The system shall work with up to a thousand HTTPS requests without crashing.
#### 2.2.2 The system shall respond to all search requests in 2 seconds.

### 2.3 Security

#### 2.3.1 The system should use https, so that the traffic between browser (or app) and the web server is encrypted.
#### 2.3.2 The system shall resist to unauthorized attempts at usage 
#### 2.3.3 System should deny requests if excessive amount of requests has been made.[Rate Limit](https://www.keycdn.com/support/rate-limiting)
#### 2.3.4 All passwords stored in the database must be hashed and encrypted.[SHA-256](https://nodejs.org/api/crypto.html) [bcrypt.js](https://www.npmjs.com/package/bcryptjs)
#### 2.3.5 The system shall check that an authorization bearer token is present and correctly formed

### 2.4 Annotations
#### 2.4.1 The platform shall support W3C Web Annotation Data Model  
#### 2.4.2 Web Annotation Protocol shall be followed to store annotations.

### 2.5 Portability

#### 2.5.1 The application shall be compatible with various Android devices and web browsers.

### 2.6 Capacity

#### 2.6.1 The system must meet the agreed capacity requirements. 
