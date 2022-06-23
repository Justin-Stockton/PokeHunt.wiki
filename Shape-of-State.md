# Example shape of state
``` ProductHunt Store Shape:
store = {
    session: {},
    productDetail: {
        productId: {
                productData,
                user: {user who owns product},
                reviews: {
                    reviewId: {
                            reviewData,
                            user: {userData}
                    },
                    optionalOrderedList: []
                }
        }
    },
    allProducts: {
        productId: {
            productData,
            user: {userData}
        },
        optionalOrderedList: []
    }
}