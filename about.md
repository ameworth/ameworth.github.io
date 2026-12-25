---
layout: page
permalink: /about
nav_order: 1
---


# About
 I am a Masters student in Pure Mathematics and Mathematical Logic at the University of Manchester, with interest in logic, computer science, and philosophy. Before that I did a BSc in Mathematics at UCL. I'm particularly interested in proof theory and formal methods with emphasis on resolution. I basically like anything complex, but I also am a big fan of beer, midwest-emo music, and cycling. Here are my top 5 songs in the last 3 months: 


### 🎵 My Top 5 Songs (Last 3 Months)

<div id="top-tracks">Loading...</div>

<script>
  const username = "Hamtser";
  const url = `https://api.listenbrainz.org/1/stats/user/${encodeURIComponent(username)}/recordings?range=this_year&count=5`;
  const box = document.getElementById("top-tracks");

  fetch(url)
    .then(response => {
      if (response.status === 204) throw new Error("No stats yet");
      if (!response.ok) throw new Error(`HTTP ${response.status}`);
      return response.json();
    })
    .then(data => {
      const list = document.createElement("ol");
      data.payload.recordings.forEach(track => {
        const item = document.createElement("li");
        item.textContent = `${track.track_name} by ${track.artist_name} (${track.listen_count} plays)`;
        list.appendChild(item);
      });
      box.replaceChildren(list);
    })
    .catch(error => {
      box.textContent = "Failed to load tracks 😢";
      console.error(error);
    });
</script>



# Contact
UCL Email: <archie.worth.23@ucl.ac.uk>\\
Personal Email: <archie.worth7@gmail.com>

<img style="float:bottom; margin-bottom:10px; width:300px; height:auto;"
     src="{{ site.baseurl }}/assets/img/cwoffee.png" 
     alt="Cwoffee" 
     class="bottom-img"
/>

