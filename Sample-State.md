``` javascript

{
    entities: {
        users: {
            1: {
                id: 1,
                firstName: "jasmine",
                email: "jasmine123@gmail.com"
            },
            2: {
                id: 2,
                firstName: "tony",
                email: "tchen@yahoo.com"
            }, 
            33: {
                id: 33,
                firstName: "miumiu",
                email: "miu_lin@aol.com"
            }
        },

        comments: {
            3: {
                id: 3,
                comment: "this pokeball is so well made!",
                rating: 5,
                authorId: 1,
                productId: 5
            },
            4: {
                id: 4,
                comment: "this keychain was very poorly made",
                rating: 1,
                authorId: 2,
                productId: 6
            }
        },

        product: {
            5: {
                id: 5,
                productName: "eevee pokeball",
                description: "pokeball styled terrarium",
                price: $50,
                sellerId: 33
            },
            6: {
                id: 6,
                productName: "yuri on ice keychain",
                description: "well made yuri on ice keychain",
                price: $5,
                sellerId 1            
            }
        },

        cart: {
            7: {
                id: 7,
                buyerId: 1,
                productIds: [5]
                totalCost: 50,
                quantity: 1
            },
            8: {
                id: 8,
                buyerId: 2,
                productIds: [6]
                quantity: 100,
                totalCost: 500
            }
        },
        productCart: {
            9: {
                id: 9,
                cartId: 8,
                productId: 6
            },
            10: {
                id: 10,
                cartId: 7,
                productId: 5
            } 
        },
    },
    ui: {
      loading: true/false
    },
    errors: {
      login: ["Incorrect username/password"],
    },
    session: {
      current_user: 2
    }
}

```