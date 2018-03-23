### CHALLENGE
_So I have separated the reducer for hotel search- one that shows the search result for a single room and the other that shows the search result for multiple rooms. Not eluding the fact that the single component was responsible for showing all the outcome (either it was single search result, multiple or just browsing the product itself). The problem was now that, I have written a couple of conditioners which were not necessary, and it started to become really complicated_

### LESSON LEARNT
I maintained a single result for all the searches, and also a single action with a dynamic parameter(routeTo), That way, they can be only one search result held in state, and the user has the option to chose where to route to, and that produced a simplified state which resulted in a simple component and a simple conditioner 

```jsx
// 0 is the id or value for all hotels

let routeTo = hotelId == 0 ? routeLinks.search.hotels : hotelUrl            

hotelPostRequest(
                'SEARCH_ALL_HOTELS',
                'https://staging.minebling.com/TamTamDevAPI/api/Hotels',
                postStructure,
                this.props.history,
                routeTo
            )
```

