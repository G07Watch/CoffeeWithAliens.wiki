## Frontend Routes
Components nested as follows:

 * `Root`

   * `App`

     * `Nav-List`
     * `HashRouter`
      
       *(Main Div)
     * `Footer`

Routes to render components between the `Header` and `Footer`.

 * `/`

    * `StaticIndex`

  * `/signup`

     * `SignUpForm`

  * `/signin`

     * `SignInForm`

  * `/coffee_times`

     * `CoffeeTimeIndex`

   * `/coffee_times/:city`

      * `CoffeTimeIndex CityItem render route `

        * `/coffee_times/:city/:coffee_id`

          * `CoffeeTimeIndex City CoffeeTimeShow subroute`

   * `/coffee_times/:coffee_id`

      * `CoffeeTimeShow`

   * `/profile`

     * `UserDashboard`

   * `/profile/history`

     * `UserDashboardHistory`
	
   * `/users/edit`

     * `UserEditForm`
