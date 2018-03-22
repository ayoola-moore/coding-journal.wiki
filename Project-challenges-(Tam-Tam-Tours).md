### CHALLENGE
_So at some point in my code, I was basically experiencing a duplication of content coming from API. My initial thought was geared towards my composition method, while that could be the case, it took me a while to discovery it was intend as a result of the api, and I add to group using a different paramater rather than the one I was using_

### LESSON LEARNT
Know your problems, don't overlook the network tab

### CHALLENGE
_So I have separated the reducer for hotel search- one that shows the search result for a single room and the other that shows the search result for multiple rooms. Not eluding the fact that the single component was responsible for showing all the outcome (either it was single search result, multiple or just browsing the product itself). The problem was now that, I have write a couple of conditioners which where not necessary, and it started to become really complicated_

### LESSON LEARNT
I maintained a single result for all the searches, and also a single action with a dynamic parameter(routeTo), That way, they can be only one search result held in state, and the user has the option to chose where to route to, and that produced a simplified state which result a simple component and a simple conditioner 
`
// 0 is the id or value for all hotels
let routeTo = hotelId == 0 ? routeLinks.search.hotels : hotelUrl            
hotelPostRequest(
                'SEARCH_ALL_HOTELS',
                'https://staging.minebling.com/TamTamDevAPI/api/Hotels',
                postStructure,
                this.props.history,
                routeTo
            )
`


