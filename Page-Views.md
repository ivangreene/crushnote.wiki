

## Landing Page now contains only one component: `<SignUp />`, I've added some quick link at the bottom to get to other pages while this is being wired up.

![](http://i.imgur.com/Cr4D2P3l.jpg)

## The `<MainView />` (accessed '/main') component uses PureCSS grids for layout and is made up of the components: 

`<Stats />` which calls the database and returns Usernames and game record in a `<PlayeListDetail />` component, and has a button to incorporate a start game action.

`<Chat />` Is the socket.io 'main lobby' chat component

`<GameList />` Not made yet as it has no data to pull down from

![](https://i.imgur.com/P2gdswu.png)


## The work-in-progress `<GameView /> component again uses PureCSS grids for layout (accessed '/game' route)


![](https://i.imgur.com/B1lhVes.png)

Players are now held in a single `<PlayerMount />` component, removed PlayerHud and TopNavBar, rendering most things on this page.

![](http://i.imgur.com/vZwbMbOl.jpg)

The `<DiscardPile />` Component now shows the remaining cards in the deck on top and flips on hover to display the short 
hand explanation of card actions.
![](http://i.imgur.com/IGbEjt3l.jpg)
![](http://i.imgur.com/AdpOqh0l.jpg)
![](http://i.imgur.com/oX9MK3Nl.jpg)



Show Cards stills shows a list  see all cards with zooming for detail
![](https://i.imgur.com/YBleEk6.png)