In this diagram we can see all the behaviors that can be performed by the different types of users within the application.

![use-case-diagram](https://github.com/denmoujalli/proyecto-ets-daw/blob/main/img/use-cases.png)

## Actors 
  | Actor | Customer |
  | ------------- | ------------- |
  | Description | Customer that makes use of the application | |
  | Features | Can only perform common functions of the application | 
  | Relationships | With Premium actor |
  | References | Search for products |
  | Notes |   |
  | Author | Kevin Ruiz Díaz and Denisse Moujalli Totesaut |
  | Date | 03/15/2022 |
  
  | Actor  | Premium |
  | ------------- | ------------- |
  | Description | Customer using the application with premium category |
  | Features | Can perform common application functions, in addition to those reserved for Premium customers  |
  | Relationships | With customer actor  |
  | References | Search products and access offers  |
  | Notes  |   |
  | Author | Kevin Ruiz Díaz and Denisse Moujalli Totesaut |
  | Date  | 15/03/2022  |

  | Actor  | Establishment |
  | ------------- | ------------- |
  | Description | Sales center or supermarket offering from our application |
  | Features |  |
  | Relationships |  |
  | References  | Offer products and publish offers  |
  | Notes  |   |
  | Author | Kevin Ruiz Díaz and Denisse Moujalli Totesaut |
  | Date| 15/03/2022  |

  | Actor  | GPS |
  | ------------- | ------------- |
  | Description | System in charge of performing localization functions |
  | Features |  |
  | Relationships |  |
  | References  | Locate center |
  | Notes  |   |
  | Author | Kevin Ruiz Díaz and Denisse Moujalli Totesaut |
  | Date| 15/03/2022  |

  ## Use cases
  | Use Case  | Search for products |
  | ------------- | ------------- |
  | Sources  | Price Tracker project document |
  | Actor  | Customer and Premium |
  | Description  | Both regular and Premium customers will be able to search for products from the application |
  | Basic flow | Customers will identify themselves and then have the ability to search for products that are available |
  | Pre-conditions | Perform identification |
  | Post-conditions  |   |
  | Requirements  |   |
  | Notes  |   |
  | Author | Kevin Ruiz Díaz and Denisse Moujalli Totesaut |
  | Date | 15/03/2022  |

  | Use Case  | Search for products |
  | ------------- | ------------- |
  | Sources  | Price Tracker project document |
  | Actor  | Premium |
  | Description | Premium customers will be able to access special offers, only available to those who belong to this membership |
  | Basic flow  | Customers must subscribe to become Premium users, at which point they will be eligible for offers that are only redeemable for the following |
  | Pre-conditions  | Perform identification |
  | Post-conditions  | Accumulate points when accessing special offers |
  | Requirements  | Paid Premium customer subscription |
  | Notes  |   |
  | Author | Kevin Ruiz Díaz and Denisse Moujalli Totesaut |
  | Date  | 15/03/2022  |

  | Use Case  | Search for products |
  | ------------- | ------------- |
  | Sources  | Price Tracker project document |
  | Actor  | Premium |
  | Description  | Premium customers accumulate points when making use of special offers |
  | Basic flow  | Customers must subscribe to become Premium users, then they will be able to access special offers and, by accessing these, they will accumulate points that they can later redeem for better offers |
  | Pre-conditions  | Identify and make use of special offers |
  | Post-conditions  | |
  | Requirements  | Paid Premium customer subscription |
  | Notes  |   |
  | Author | Kevin Ruiz Díaz and Denisse Moujalli Totesaut |
  | Date  | 15/03/2022  |

  | Use Case  | Search for products |
  | ------------- | ------------- |
  | Sources  | Price Tracker project document |
  | Actor  | Establishment |
  | Description  | The establishments will offer products from the application available to customers |
  | Basic flow  | Supermarkets or points of sale will identify themselves as such in the application and then publish the products they offer |
  | Pre-conditions  | Perform identification |
  | Post-conditions  | |
  | Requirements  | |
  | Notes  |   |
  | Author | Kevin Ruiz Díaz and Denisse Moujalli Totesaut |
  | Date  | 15/03/2022  |

  | Use Case  | Search for products |
  | ------------- | ------------- |
  | Sources  | Price Tracker project document |
  | Actor  | Establishment |
  | Description  | The establishments will publish offers from the application available to customers |
  | Basic flow  | Supermarkets or points of sale will identify themselves as such in the application and will then publish special offers on the products they carry |
  | Pre-conditions  | Perform identification |
  | Post-conditions  | |
  | Requirements  | |
  | Notes  |   |
  | Author | Kevin Ruiz Díaz and Denisse Moujalli Totesaut |
  | Date  | 15/03/2022  |

  | Use Case  | Search for products |
  | ------------- | ------------- |
  | Sources  | Price Tracker project document |
  | Actor  | GPS|
  | Description  | The GPS will be in charge of locating the centers that have the products required by the customer |
  | Basic flow  | A customer will look for a product or offer that interests him, and this system will show him in which centers he can find it |
  | Pre-conditions  | |
  | Post-conditions  | |
  | Requirements  | |
  | Notes  |   |
  | Author | Kevin Ruiz Díaz and Denisse Moujalli Totesaut |
  | Date  | 15/03/2022  |