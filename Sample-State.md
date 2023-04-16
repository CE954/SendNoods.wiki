```js
{ 
    entities: {
        users: {
            1: {
                id: 1,
                name: 'John Doe',
                email: 'john@gmail.com`,
            },
        },
        products: {
            1: {
                id: 1,
                name: 'Spicy kimchi noodles',
                desc: 'Spicy noodles with kimchi',
                price: 5.00
            },
            2: {
                id: 2,
                name: 'Yellow curry noodles',
                desc: 'Noodles with yellow curry',
                price: 5.00
            },
        },
        reviews: {
            1: {
                id: 1,
                userId: 1,
                productId: 1,
                body: 'This is a great product',
                rating: 5
            },
        },
        cartItems: {
            1: {
                id: 1,
                userId: 1,
                productId: 1,
                quantity: 1
            },
        },
    },
    errors: {
        login: ['Invalid username or password'],
        reviewForm: ['Body cannot be blank']
    },
    ui: {
        loading: true/false,
        sideMenuOpen: true/false,
    }, 
    session: {
        currentUserId: 1,
    },
}
```