# Glossary
**Article:** A piece of writing on a specific subject on the traders platform that users write.

**Basic user:** A person who is registered to the system and can access the basic functionalities like creating a portfolio and keeping track of their profit/loss, following other users, portfolios and trading equipment, sharing, commenting and rating articles.

**Buy Order:** Order given by the trading users, in order to make an investment on a specific trading equipment at a specific price.

**Economic Event:** Events that have an effect on trading equipments such as Interest Rate Decision in Turkey.

**Guest:** A person who is not signed-in.

**Investment:** An asset or item acquired with the goal of generating income or appreciation.

**Moving average:** a succession of averages derived from successive segments of a series of values.

**Privacy:** Users can be private or public. Privacy states if a user private or not.

**Portfolio:** A collection of trading equipment that user puts together to follow.

**Prediction Success Rate:** The ratio of prediction success that is about trading equipment's price in the future and the ratio of prediction success can be seen in the user profile.

**Profit/Loss:** the difference between the amount earned and the amount spent in buying, operating, or producing any trading equipment.

**Recommendation System:** An information filtering system that uses a collaborative filtering to present information on items and products that are likely to be of interest to the user.

**Registration:** Signing up to Papel.xyz.

**Registered User:** Basic or trading users.

**Semantic search:** A data searching technique in a which a search query aims to not only find keywords, but to determine the intent and contextual meaning of the the words a person is using for search.

**Sign up:** the action of enrolling for the system.

**System:** The entire application with every feature, for both web and Android.

**Trading user:** A person who is register to the system and the user who has capabilities of basic user and is capable of trading/investing in any trading equipment.

**Trading equipment:** Materials that can buy or sell in the platform such as indices, stocks, ETFs, commodities, currencies, funds, bonds and cryptocurrencies.

**User:** Registered and guest users.

**Username:**  A unique name of identification used by a registered user.

# Requirements

## 1. Functional Requirements

- ### 1.1 User Requirements

    - #### 1.1.1. Common User Requirements

        - ##### 1.1.1.1. Sign Up Requirements
            - **1.1.1.1.1.** Guest users shall be able to sign up to the platform providing necessary information, i.e. Name, surname, e-mail address and location. Also IBAN and Turkish Identification Number(TC) to sign in as trading user.
            - **1.1.1.1.2.** Guest users shall be able to provide their location information via Google Maps.
            - **1.1.1.1.3.** After guest users completing the processes 1.1.1.1.1 and 1.1.1.1.2 they shall be able to validate their e-mail addresses by visiting the link that is sent to their e-mail address. 
            - **1.1.1.1.4.** Guest users shall be able to sign up to the platform using their Google account. Location shall be given by the user after signing up. Also IBAN and Turkish Identification Number(TC) to sign in as trading user.
            - **1.1.1.1.5.** Traders are required to provide an ID number and an IBAN while signing up.

        - ##### 1.1.1.2. Sign In Requirements
            - **1.1.1.2.1.** Registered users shall be able to sign in with their e-mail address and password.
            - **1.1.1.2.2.** Registered users should be able to sign in with their Google account.

        - ##### 1.1.1.3. Profile Requirements
            - **1.1.1.3.1.** Registered users profiles shall be either public or private to the other registered users.
            - **1.1.1.3.2.** Registered users shall follow the registered users having private profiles to see private contents in a profile.
            - **1.1.1.3.3.** Name, surname, location, prediction success rate and profile biography shall be public to every registered user and guest.

        - ##### 1.1.1.4. Portfolio Requirements
            - **1.1.1.4.1.** Users shall have at least one portfolio.
            - **1.1.1.4.2.** Users shall be able to create portfolios.
            - **1.1.1.4.3.** Users shall be able to rename portfolios.
            - **1.1.1.4.4.** Users shall be able to delete portfolios.
            - **1.1.1.4.5.** Users shall have private and public portfolios and be able to share their public portfolio in their profile page and follow other shared portfolios.
            - **1.1.1.4.6.** Users shall be able to add trading equipments to their portfolio.
            - **1.1.1.4.7.** Users shall be able to remove trading equipments from their portfolio.

        - ##### 1.1.1.5. User Specific Events Requirements
            - **1.1.1.5.1.** Users shall be able to have an **Events** section. In this section, users can chase economic events with different significance levels from 1 to 3.
            - **1.1.1.5.2.** Users should be able to filter economic events by considering their significance level, date and country base.

        - ##### 1.1.1.6. Profit/Loss Requirements
            - **1.1.1.6.1.** Users shall have a **Profit/Loss** section which is private to the user.

        - ##### 1.1.1.7. Article Requirements
            - **1.1.1.7.1.** Registered users shall be able to share their ideas as articles.
            - **1.1.1.7.2.** Registered users shall be able to comment on the articles.
            - **1.1.1.7.3.** Registered users shall be able to like or dislike the articles.
            - **1.1.1.7.4.** All articles reagardles of author's privacy shall be able to be seen by other users.
            - **1.1.1.7.5.** All comments reagardles of author's privacy shall be able to be seen by other users.
            - **1.1.1.7.6.** All article scorings reagardles of author's privacy shall be able to be seen by other users.
            - **1.1.1.7.7.** Articles shall be able to optionally contain image on top of the text part.
        - ##### 1.1.1.8. Alert Requirements
            - **1.1.1.8.1.** Registered users shall be able to set alerts for trading equipments.
            - **1.1.1.8.2.** Registered users shall be able to set alerts for events.
        - ##### 1.1.1.9. Prediction Requirements
            - **1.1.1.9.1.** Predictions shall be in the form of multiple choice question with two options: value will decrease and increase.
            - **1.1.1.9.2.** Registered users shall be able to make predictions about the trading equipments. 
            - **1.1.1.9.3.** Registered user's prediction success rate for all trading equipments shall be available on their profile.

        - ##### 1.1.1.10. Searching Requirements
            - **1.1.1.10.1.** Registered users shall be able to search for other users.
            - **1.1.1.10.2.** Registered users shall be able to search for other users by location.
            - **1.1.1.10.3.** Registered users shall be able to search for trading equipments.
            - **1.1.1.10.4.** Registered users shall be able to search for events.

        - ##### 1.1.1.11. Social Requirements
            - **1.1.1.11.1.** Registered users shall be able send follow requests to other users.
            - **1.1.1.11.2.** Registered users with private profiles shall be able accept or decline follow requests.
            - **1.1.1.11.3.** Registered users shall be able follow trading equipments.
            - **1.1.1.11.4.** Registered users shall be able comment on trading equipments.

    - #### 1.1.2. Basic User Requirements
        - **1.1.2.1.** Basic users shall be able to see their profit/loss amount in terms of the currency they choose by manually entering their investments.

    - #### 1.1.3. Trader User Requirements
        - **1.1.3.1.** Traders shall be able to see their profit/loss amount in terms of the currency they choose by both manually entering their investments and using the investments they made in the Traders Platform.
        - **1.1.3.2.** Traders shall be able to trade indices, stocks, ETFs, commodities, currencies, funds, bonds, and cryptocurrencies.
        - **1.1.3.3.** Traders shall have a **My Investments** section.

    - #### 1.1.4. Guest Requirements
        - **1.1.4.1.** Guests shall be able to view prices of trading equipments, user comments,articles and events.
        - **1.1.4.1.** Guests shall be able to use searching functionality.


- ### 1.2. System Requirements

    - #### 1.2.1. Searching Requirements
        - **1.2.1.1.** System shall consider all the information available in user profiles, trading equipments, events and articles while performing the search.
        - **1.2.1.1.** System shall allow semantic search. System shall also display the users, trading equipments and articles that have semantic relationship with the search tags in the search results.

    - #### 1.2.2. Events Requirements
        - **1.2.2.1.** Events shall have different significance levels from 0 stars to 3 stars. 
        - **1.2.2.2.** Events shall be filtered by date, significance levels and country base.

    - #### 1.2.3. Investments Requirements
        - **1.2.3.1.** Investments shall be made with any trading equipment.
        - **1.2.3.2.** Investments section shall be private to user.
        - **1.2.3.3.** Investments should contain some functionality such as buy/sell order for a specified rate, set a stop/loss limit.

    - #### 1.2.4. Trading Equipment Requirements

        - ##### 1.2.4.1 Trading Equipment Examples
            - **1.2.4.1.1.** Indicies
                - **1.2.4.1.1.1.** S&P 500
                - **1.2.4.1.1.2.** Dow 30
                - **1.2.4.1.1.3.** Nasdaq 100
            - **1.2.4.1.2.** Stocks
                - **1.2.4.1.2.1.** General Electric Company (GE)
                - **1.2.4.1.2.2.** Microsoft Corporation (MSFT)
                - **1.2.4.1.2.3.** HP Inc. (HPQ)
            - **1.2.4.1.3.** ETFs
                - **1.2.4.1.3.1.** SPDR S&P 500 ETF (SPY)
                - **1.2.4.1.3.2.** Invesco QQQ Trust (QQQ)
                - **1.2.4.1.3.3.** iShares Gold Trust (IAU)
            - **1.2.4.1.4.** Commodities
                - **1.2.4.1.4.1.** Gold
                - **1.2.4.1.4.2.** Silver
                - **1.2.4.1.4.3.** Crude Oil
            - **1.2.4.1.5.** Currencies
                - **1.2.4.1.5.1.** USD
                - **1.2.4.1.5.2.** EUR
                - **1.2.4.1.5.3.** TRY
            - **1.2.4.1.6.** Funds
                - **1.2.4.1.6.1.** Pimco Total Return (PTTAX)
                - **1.2.4.1.6.2.** Vanguard Total Stock Market Index Fund (VTSMX)
                - **1.2.4.1.6.3.** American Funds Growth Fund of America (AGTHX)
            - **1.2.4.1.7.** Bonds
                - **1.2.4.1.7.1.** Treasury Bonds
                - **1.2.4.1.7.2.** Municipal Bonds
                - **1.2.4.1.7.3.** Corporate Bonds
            - **1.2.4.1.8.** Cryptocurrencies
                - **1.2.4.1.8.1.** Bitcoin
                - **1.2.4.1.8.2.** Ethereum
                - **1.2.4.1.8.3.** Monero

        - ##### 1.2.4.2. Trading Equipment Functionality
            - **1.2.4.2.1.** Trade equipments should have some functionality such as the previous close, the percentage change with the previous close, amount change with the previous close, day’s range, and moving averages.

    - #### 1.2.5. Alert Requirements
        - **1.2.5.1.** System shall be able to notify the users in accordance to their alerts.

    - #### 1.2.6. Recommendation Requirements
        - **1.2.6.1.** System should recommend articles or trading equipments to the users based on their reading and search histories.

## 2. Non-functional Requirements

- ### 2.1. Accessibility and Availability
    - **2.1.1.** The system should work on web browsers that supports Javascript ES6.
        - **2.1.1.1.** Chrome 58 and above
        - **2.1.1.2.** Firefox 54 and above
        - **2.1.1.3.** Edge 14 and above
        - **2.1.1.4.** Safari 10 and above
    - **2.1.2.** The system should be available %99 of the time.
    - **2.1.3.** The application shall be provided for both web browsers and Android mobile devices.

- ### 2.2. Performance and Response Time
    - **2.2.1.** The system shall work with up to a thousand HTTPS requests without crashing.
    - **2.2.2.** The system shall respond to all search requests under 5 seconds.

- ### 2.3. Security
    - **2.3.1.** The system should use https, so that the traffic between browser (or app) and the web server is encrypted.
    - **2.3.2.** System should deny requests if excessive amount of requests has been made.
        - **2.3.2.1.** Rate-Limit protocol will be provided by our hosting company.
        - **2.3.2.2.** System accepts HTTP requests up to 1000.
    - **2.3.3.** All passwords stored in the database must be hashed and encrypted by npm bcryptjs package.
    - **2.3.4.** The system shall check that an authorization bearer token is present and correctly formed

- ### 2.4. Annotations
    - **2.4.1.** The platform shall support W3C Web Annotation Data Model
    - **2.4.2.** W3C Web Annotation Protocol shall be followed to store annotations.

- ### 2.5. Portability
     - **2.5.1.** The application shall be compatible with devices with Android version greater than 7.0 and web browsers that supports Javascript ES6.

- ### 2.6. Capacity
     - **2.6.1.** The system must meet the agreed capacity requirements.