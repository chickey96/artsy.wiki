```
{
  entities: {
     users: {
	  1: {
		id: 1,
		username: “wryn”,
                email: "wryn@gmail.com"
	  },
	  2: {
		id: 2,
		username: “Moira”,
                email: "moi_thai@aol.com"
  	  },
	  3: {
		id: 3,
		username: “charlie”,
                email: "c_brown@snoopdog.org"
	  }
	},
	products: {
	  17: {
		id: 17,
		title: “warped sound”,
		artist_id: 2,
		price: 75.00,
		media_type: “clay”
	  },

	  31: {
		id: 31,
		title: “untitled 76”,
		artist_id: 1,
		price: 5.00,
		media_type: “charcoal”
	  },
	   56: {
		id: 56,
		title: “combustible”,
		artist_id: 1,
		price: 25.00,
		media_type: “charcoal, acrylic, collage”
	  },
	},
        comments: {
	  10: {
		id: 10,
		body: “great work!”,
                user_id: 1,
		product_id: 17
	  },

	  20: {
		id: 20,
		body: “love the detail”,
                user_id: 3,
		product_id: 31
	  },
	},
	carts: {
	  12: {
	     id: 12,
		user_id: 3,
		product_id: 17
	  },
	  12: {
	     id: 12,
		user_id: 3,
		product_id: 56
	  },
	  16: {
	     id: 16,
		user_id: 2,
		product_id: 31
	  },
	  16: {
	     id: 16,
		user_id: 2,
		product_id: 56
	  }, 

	},
  },
  ui: {
	modal: “Sign in”
  },
  errors: {
	login: [“Login not found”]
  },
  session: { 
        currentUserId: 1 
  }
}
```