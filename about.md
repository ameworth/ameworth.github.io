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
  (async function() {
    const username = 'Hamtser';
    const range = 'this_month'; // Options: this_week, this_month, week, month
    const limit = 5;           // Number of songs to display
    const container = document.getElementById('lb-top-tracks');

    try {
      const response = await fetch(`https://listenbrainz.org{username}/recordings?range=${range}&count=${limit}`);
      const data = await response.json();
      const tracks = data.payload?.recordings;

      if (!tracks || tracks.length === 0) {
        container.innerHTML = '<p>No recent listening stats available.</p>';
        return;
      }

      const listItems = tracks.map(track => 
        `<li><strong>${track.track_name}</strong> — ${track.artist_name} (${track.listen_count} plays)</li>`
      ).join('');

      container.innerHTML = `<ol>${listItems}</ol>`;
    } catch (error) {
      container.innerHTML = '<p>Could not load ListenBrainz stats.</p>';
    }
  })();
</script>



# Contact
UCL Email: <archie.worth.23@ucl.ac.uk>\\
Personal Email: <archie.worth7@gmail.com>

<img style="float:bottom; margin-bottom:10px; width:300px; height:auto;"
     src="{{ site.baseurl }}/assets/img/cwoffee.png" 
     alt="Cwoffee" 
     class="bottom-img"
/>

