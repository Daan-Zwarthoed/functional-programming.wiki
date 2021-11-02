```
async function getStuff() {
  await getPopularArtistsWorld().then((popularArtists) => {
    console.log("worldArtist:", popularArtists[0].name);
  });
  await getPopularTracksWorld().then((popularTracks) => {
    console.log("worldTrack:", popularTracks[0].name);
  });
  await getPopularArtistsCountry(country).then((popularArtists) => {
    console.log("countryArtist:", popularArtists[0].name);
  });
  await getPopularTracksCountry(country).then((popularTracks) => {
    console.log("countryTrack:", popularTracks[0].name);
  });
}
```

Hier call ik alle getters in de fetches.js om de meest populaire artiest/nummer voor het geselecteerde land en de wereld op te halen. Dit log ik dan met daarvoor wat het is.