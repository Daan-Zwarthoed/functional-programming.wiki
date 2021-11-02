```
import axios from "axios";

// Fetched de populaire nummers van een land
export function getPopularTracksCountry(country) {
  return axios
    .request(`http://ws.audioscrobbler.com/2.0/?method=geo.gettoptracks&country=${country}&limit=1000&api_key=424df88f98fb9a993131121f6457c381&format=json`)
    .then(function (response) {
      return response.data.tracks.track;
    })
    .catch(function (error) {
      console.error(error);
    });
}

// Fetched de populaire artiesten van een land
export function getPopularArtistsCountry(country) {
  return axios
    .request(`http://ws.audioscrobbler.com/2.0/?method=geo.gettopartists&country=${country}&limit=50&api_key=424df88f98fb9a993131121f6457c381&format=json`)
    .then(function (response) {
      return response.data.topartists.artist;
    })
    .catch(function (error) {
      console.error(error);
    });
}
```

Hier haal ik voor elk land de 50 meest populaire artiesten en nummers op. Daarna return ik die lijst.

