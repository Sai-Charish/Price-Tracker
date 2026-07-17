# Database Design

Core entities:

-   User
-   Product
-   ProductSnapshot
-   PriceHistory
-   UserTrackedProduct
-   Alert
-   Notification

Design goals: - Avoid duplicate products. - Keep immutable price
history. - Separate user-specific preferences from shared product data.
