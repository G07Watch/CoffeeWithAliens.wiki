```js

{
 entities:{
   coffee_times : {
	1:{
	id: 1,
	host_id: 4,
	city_id: 12,
	location: "Titan",
	date: "Wednesday October 16",
	start_time: "18:30"
	available_seats: 2,
	},
	2:{
	id: 2,
	host_id: 5,
	city_id: 12,
	location: "Kuiper Belt",
	date: "Wednesday October 23",
	start_time: "18:30"
	available_seats: 2,
	},
    }
   hosts: {
	4: {
	  id: 4,
	  user_id: 15,
	  facebook_account: "Thor@facebook"
	  intro:  "Some intro stuff!"
	  story:  "A riveting story!"
	  topics: "Topics I'd like to discuss!"
	},
	5: {
	  id: 5,
	  user_id: 20,
	  facebook_account: "InvaderZim@facebook"
	  intro:  "Some intro stuff!"
	  story:  "A riveting story!"
	  topics: "Topics I'd like to discuss!"
	},
   cities:{
	12: {
	   id: 12
	   name: "Solar"
	    },

  errors: {}
  session: { currentUserId: 16 
         16: {
             id: 16
             name: "Garvin"
             user_coffee_times:{ 
                   1:{
	               id: 1,
	               host_id: 4,
	               city_id: 12,
	               location: "Titan",
	               date: "Wednesday October 16",
	               start_time: "18:30"
	               available_seats: 2,
	             }
           }
         }
        }  
  },
}