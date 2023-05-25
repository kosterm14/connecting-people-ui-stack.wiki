* [Chatroom](https://github.com/kosterm14/connecting-people-ui-stack/wiki/Bouwen#chatroom)
* [HTML](https://github.com/kosterm14/connecting-people-ui-stack/wiki/Bouwen#html)
* [CSS](https://github.com/kosterm14/connecting-people-ui-stack/wiki/Bouwen#css)
* [JS](https://github.com/kosterm14/connecting-people-ui-stack/wiki/Bouwen#js)

## Chatroom
Ik heb verschillende states toegevoegd aan mijn chatroom om zo een empty, loading en offline state te hebben.

<img src= "https://github.com/kosterm14/connecting-people-ui-stack/assets/61830362/05dcb738-c88c-4eb9-98d1-7480e922c076" width= 600px>

## HTML
Ik voegde de states toe aan de HTML en heb deze met behulp van Javascript op `display: none` gezet als deze niet nodig waren.

``` html
<!-- State messages -->
    <span class="loading">Berichten aan het inladen...</span>
    <span class="empty">Er zijn nog geen berichten hier, typ iets om te kijken of er iemand reageert.</span>
    <span class="offline">Er gaat iets mis met de verbinding, we proberen de connectie te herstellen...</span>
```

## CSS
Met de CSS verander ik de `color` en `font-size` van de spans. Ik heb ervoor gekozen om de offline state altijd op `display: none` te zetten omdat je nooit in mijn chatroom zal zijn zonder een actieve internet verbinding. Het is dus een beetje onnodig voor mijn gevoel.

``` css
span.loading,
span.empty,
span.offline {
  padding: 2rem;
  font-size: 0.7rem;
  font-weight: lighter;
}

span.loading {
  color: light-grey;
}

span.empty {
  color: light-grey;
}

span.offline {
  color: red;
  display: none;
}
```

## JS
In de Javascript worden de states aan of uit gezet door de display style te veranderen van none naar inline indien nodig.

``` js
// State messages
const loadingState = document.querySelector('span.loading')
const emptyState = document.querySelector('span.empty')
const errorState = document.querySelector('span.offline')

// Luister naar de historie van de chat
ioServer.on('history', (history) => {
  // Als er geen historie is tonen we de empty state
  if (history.length === 0) {
    loadingState.style.display = 'none'
    emptyState.style.display = 'inline'

    // Er zijn berichten, haal de states weg en loop ze op het scherm
  } else {
    loadingState.style.display = 'none'
    emptyState.style.display = 'none'
    history.forEach((message) => {
      addMessage(message)
    })
  }
})

// Luister naar berichten van de server
ioServer.on('message', (message) => {
  loadingState.style.display = 'none'
  emptyState.style.display = 'none'
  addMessage(message)
})

// Er gaat iets mis bij het verbinden
ioServer.io.on('error', (error) => {
  loadingState.style.display = 'none'
  emptyState.style.display = 'none'
  errorState.style.display = 'inline'
})

// Poging om opnieuw te verbinden
ioServer.io.on('reconnect_attempt', (attempt) => {
  console.log('attempting reconnection')
})

// Verbinding geslaagd
ioServer.io.on('reconnect', (attempt) => {
  loadingState.style.display = 'none'
  emptyState.style.display = 'none'
  errorState.style.display = 'none'
})
```