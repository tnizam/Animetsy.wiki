``` javascript

{
    entities: {
        users: {
            1: {
                id: 1,
                username: "jasmine_lok",
                email: "jasmine123@gmail.com"
            },
            2: {
                id: 2,
                username: "tony_chen",
                email: "tchen@yahoo.com"
            }, 
            33: {
                id: 33,
                username: "miumiu",
                email: "miu_lin@aol.com"
            }
        },

        comments: {
            3: {
                id: 3,
                comment: "this pokeball is so well made!",
                rating: 5,
                author_id: 1,
                product_id: 5
            },
            4: {
                id: 4,
                comment: "this keychain was very poorly made",
                rating: 1,
                author_id: 2,
                product_id: 6
            }
        },

        product: {
            5: {
                id: 5,
                product_name: "eevee pokeball",
                description: "pokeball styled terrarium",
                price: $50,
                image_url: "poke.com/eevee",
                seller_id: 33
            },
            6: {
                id: 6,
                product_name: "yuri on ice keychain",
                description: "well made yuri on ice keychain",
                price: $5,
                image_url: "yurionice.com/45345",
                seller_id: 1            
            }
        },

        cart: {
            7: {
                id: 7,
                product_id: 5,
                buyer_id: 1,
                total_cost: 50,
                quantity: 1
            },
            8: {
                id: 8,
                product_id: 6,
                buyer_id: 2,
                quantity: 100,
                total_cost: 500
            }

        }
    }
}

```