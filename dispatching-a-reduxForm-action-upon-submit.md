### CHALLENGE
_Literally, I have struggled with dispatching an action from an handleSubmit method when using a reduxForm. The normal way was using the mapDTP which I can access via props._

### LESSON LEARNT
pass in dispatch as a parameter to your handleSubmit handler and return the dispatch. I am not sure If it's a method applicable to reduxForm alone to it's a generally method

    **handleSubmit = (hotel, dispatch) => {**
        let roomArray = [];
        const room = Object.values(hotel.rooms)
        room && room.length > 0 && room.map((room)=>{
            if(typeof room === 'object'){
                roomArray.push(room)
            }
        })

        const postStructure= {
            From: hotel.bookingDate.startDate,
            To: hotel.bookingDate.endDate,
            HotelId: hotel.hotelId,
            Rooms: hotel.rooms.noOfRooms,
            Customers: roomArray
        }

        let hotelId = hotel.hotelId;

        let hotelUrl = makeUrl(this.hotelName, hotelId)

        // 0 is the id or value for all hotels
        let routeTo = hotelId == 0 ? routeLinks.search.hotels : hotelUrl

        **return dispatch(**
            hotelPostRequest(
                'SEARCH_ALL_HOTELS',
                'https://staging.minebling.com/TamTamDevAPI/api/Hotels',
                postStructure,
                this.props.history,
                routeTo
            )
        )
    }`
`