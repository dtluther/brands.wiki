```
{
    entities: {
        users: {
            1: {
                id: 1,
                username: user_1
            },
            2: {
                id: 2,
                username: user_2
            }
        },
        brands: {
            1: {
                id: 1,
                brand_name: sample_brand_1
            }
            2: {
                id: 2,
                brand_name: sample_brand_2
            }
        },
        products: {
            1: {
                id: 1,
                make_id (brand): 2
            },
            2: {
                id: 2,
                make_id: 1
            }
            3: {
                id: 3,
                make_id: 2
            }
        }
    },
    errors: {
        login: ["Incorrect username/password combination"],
        brandForm: ["Brand name cannot be blank"],
        productForm: ["Product must have a name", "Product price cannot be greater than 100"]
    }
    session: {
        currentUser: {
            id: 2,
            username: user_2
            }
        }
    }
}
```