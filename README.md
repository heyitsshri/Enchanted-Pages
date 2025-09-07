# Enchanted-Pages
Enchanted Pages is a cozy corner for book lovers—a place to discover new reads, share reviews, and get lost in the magic of stories.
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Enchanted Pages</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>
    body {
      font-family: 'Georgia', serif;
      background-color: #f5f0ff;
      color: #333;
      margin: 0;
      padding: 0;
    }

    /* Hero Section */
    .hero {
      background: linear-gradient(to right, #6b4cb6, #a084e8);
      color: white;
      text-align: center;
      padding: 5rem 2rem 4rem;
    }

    .hero h1 {
      font-size: 3rem;
      margin-bottom: 1rem;
    }

    .hero p {
      font-size: 1.25rem;
      margin-bottom: 2rem;
    }

    .hero button {
      padding: 0.75rem 1.5rem;
      font-size: 1rem;
      background-color: white;
      color: #6b4cb6;
      border: none;
      border-radius: 8px;
      cursor: pointer;
      transition: background 0.3s;
    }

    .hero button:hover {
      background-color: #f5f0ff;
    }

    .container {
      max-width: 800px;
      margin: 2rem auto;
      padding: 1rem;
    }

    .search-bar {
      text-align: center;
      margin-bottom: 2rem;
    }

    #search {
      padding: 0.5rem;
      width: 60%;
      max-width: 400px;
      border: 1px solid #ccc;
      border-radius: 5px;
    }

    #search-btn {
      padding: 0.5rem 1rem;
      background-color: #6b4cb6;
      color: white;
      border: none;
      border-radius: 5px;
      cursor: pointer;
      margin-left: 0.5rem;
    }

    .review {
      background-color: white;
      padding: 1rem;
      margin-bottom: 2rem;
      border-radius: 10px;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
    }

    h2 {
      color: #6b4cb6;
    }

    .rating {
      color: #ffb703;
    }

    html {
      scroll-behavior: smooth;
    }
  </style>
</head>
<body>

  <!-- Hero Section -->
  <section class="hero">
    <h1>📚 Enchanted Pages</h1>
    <p>Fantasy ✦ Romance ✦ Action ✦ Etc. — honest reviews by a reader like you!</p>
    <button onclick="document.getElementById('reviews').scrollIntoView()">Browse Reviews</button>
  </section>

  <!-- Review Section -->
  <div class="container" id="reviews">
    <div class="search-bar">
      <input type="text" id="search" placeholder="Search for a book...">
      <button id="search-btn" onclick="filterReviews()">Search</button>
    </div>

    <div class="review">
      <h2> ✨🎭🗝️ *Caraval* by Stephanie Garber</h2>
      <p><strong>Genre:</strong> Fantasy, Fiction</p>
      <p><strong>Rating:</strong> <span class="rating">★★★☆☆</span></p>
      <p><strong>Summary:</strong> Caraval is about two sisters who enter a magical, mysterious game full of wonder and danger. As they explore the enchanting world of the game, they face challenges that test their courage, trust, and cleverness. The story is packed with magic, secrets, and thrilling twists that keep you guessing until the very end.</p>
      <p><strong>Review:</strong> Caraval is full of wild magic and mind-blowing twists that keep you guessing. The whole vibe feels like a dream you don’t want to wake up from. Perfect if you’re into stories that mix mystery, danger, and a bit of sparkle.</p>
    </div>
    <div class="review">
      <h2> 🎬💖😂 *Better Than the Movies* by Lynn Painter</h2>
      <p><strong>Genre:</strong> YA Romance, Comedy</p>
      <p><strong>Rating:</strong> <span class="rating">★★★★★</span></p>
      <p><strong>Summary:</strong> Liz Buxbaum, a hopeless romantic who schemes to get her senior year crush, Michael, to notice her, even resorting to fake-dating her childhood nemesis, Wes. </p>
      <p><strong>Review:</strong> This one is seriously such a fun, chill read that hits all the right feels. The characters are real and funny, and the whole story feels like a perfect mix of laughs and sweet moments. If you want a light, cute romance that doesn’t drag, this one’s totally worth it. </p>
    </div>

    <div class="review">
      <h2> 🗡️👑🧚‍♀️ *Cruel Prince* by Holly Black</h2>
      <p><strong>Genre:</strong> Fiction, Romance, Fairy Tale</p>
      <p><strong>Rating:</strong> <span class="rating">★★★★★</span></p>
      <p><strong>Summary:</strong> Jude Duarte is a mortal girl living in the dangerous, enchanting world of Faerie, where she and her sisters were taken after their parents were murdered. Determined to belong and survive among the ruthless faeries, Jude faces cruelty, political plots, and deadly games.</p>
      <p><strong>Review:</strong> The Cruel Prince is a crazy dark fantasy with wild twists, complicated characters, and some serious faerie drama that keeps you wanting more. This book is definelty a 5 star for sure.</p>
    </div>
    <div class="review">
      <h2> ✨🃏🌹*Once Upon a Broken Heart* by Stephanie Garber </h2>
      <p><strong>Genre:</strong> Fiction, Romance, Magic</p>
      <p><strong>Rating:</strong> <span class="rating">★★★★★</span></p>
      <p><strong>Summary:</strong> Evangeline makes a risky deal with a charming but dangerous faerie prince to fix her broken heart. As she dives deeper into the magical world of faerie courts, she discovers that nothing is as simple as it seems. With love and power at stake, she must decide how far she’s willing to go—and what she’s willing to lose.</p>
      <p><strong>Review:</strong> OMG THIS BOOK!!! THIS IS A MUST-READ FOR ANYONE AND IT’S LITERALLY MY COMFORT BOOK. The characters are so well written, the world feels super real, and the romance? Total vibes. Trust me, once you start, you won’t wanna stop!!! </p>
    </div>
    <div class="review">
      <h2> 🖤🔥⚔️ *Powerless* by Lauren Roberts</h2>
       <p><strong>Genre:</strong> Fantasy, Adventure, Romance </p>
      <p><strong>Rating:</strong> <span class="rating">★★★★☆</span></p>
      <p><strong>Summary:</strong> In a world where only some people have magical powers, Paedyn is an Ordinary who fakes having abilities to survive. When she saves Prince Kai, she gets pulled into dangerous trials that could change everything. Now, she has to hide who she really is while dealing with power, secrets, and unexpected feelings.</p>
    <p><strong>Review:</strong> In my opinion, this book is really boring at first but if you push into it it gets better. I also liked the second book more than the first, but everyone's review could be different.</p>
    </div>
    <div class="review">
      <h2> 🌟🌈💖 *The Hating Game* by Sally Thorne</h2>
      <p><strong>Genre:</strong> YA Romance, Comedy</p>
      <p><strong>Rating:</strong> <span class="rating">★★☆☆☆</span></p>
      <p><strong>Summary:</strong> Lucy and Joshua are coworkers who absolutely hate each other — or so they think. When a big promotion puts them in direct competition, their rivalry intensifies... until unexpected sparks fly. What begins as sarcastic banter and petty mind games slowly turns into something much steamier and more confusing than either expected.</p>
      <p><strong>Review:</strong> Honestly, the book was kinda overhyped for me. The banter was fun, and the chemistry was there, but parts felt super slow and repetitive. It's cute, but I didn’t love it like I expected. Good for a one-time read if you're into enemies-to-lovers though.</p>
    </div>
    <div class="review">
      <h2> 💰🕵️‍♀️🏰 *The Inheritance Games* by Jennifer Lynn Barnes</h2>
      <p><strong>Genre:</strong> Mystery, Romance(little), YA</p>
      <p><strong>Rating:</strong> <span class="rating">★★★★☆</span></p>
      <p><strong>Summary:</strong> A teenage girl named Avery Hawthorne unexpectedly inherits the fortune of a mysterious billionaire she’s never met. To unlock the secrets of his will and claim her inheritance, she must navigate a mansion full of puzzles, riddles, and the billionaire’s clever grandsons who don’t trust her.</p>
      <p><strong>Review:</strong> This book was pretty good and engaging. The mystery was fun, and the characters were interesting. It was a bit predictable at times, but overall, it was an enjoyable read. </p>
    </div>
  <div class="review">
    <h2> ✨🎪🌙 *The Night Circus* by Erin Morgenstern</h2>
    <p><strong>Genre:</strong> Fantasy, Romance</p>
    <p><strong>Rating:</strong> <span class="rating">★★★★★</span></p>
    <p><strong>Summary:</strong> In a world where magic is real, two young magicians, Celia and Marco, are chosen to compete in a magical competition called the Night Circus. As they navigate the enchanting and dangerous world of magic, they discover that their feelings for each other are as powerful as the magic they wield.</p>
    <p><strong>Review:</strong> This book was amazing. The magic was so vivid and the romance was so sweet. It was a bit slow at times, but the ending was so satisfying. I would definitely recommend this book to anyone who loves fantasy and romance. </p>
  </div>
  <div class="review">
    <h2> 👑💖🌹 *The Selection* by Kiera Cass</h2>
    <p><strong>Genre:</strong> Fantasy, Romance</p>
    <p><strong>Rating:</strong> <span class="rating">★★★★☆</span></p>
    <p><strong>Summary:</strong> America Singer is a commoner who is chosen to compete in the prestigious Selection, a competition where she must woo the Prince and win his heart. As she navigates the dangerous world of the palace, she discovers that the Selection is not what it seems.</p>
    <p><strong>Review:</strong> This book was a bit slow at first, but it picked up and the romance was so sweet. The characters were well-written and the world was so vivid. I would definitely recommend this book to anyone who loves fantasy and romance. </p>
  </div>
<div class="review">
    <h2> 💥🖤🔪*Shatter Me* by Tahereh Mafi</h2>
    <p><strong>Genre:</strong> Dystopian, Romance, Young Adult</p>
    <p><strong>Rating:</strong> <span class="rating">★★★★★</span></p>
    <p><strong>Summary:</strong> Juliette has a lethal touch that no one can get close to, and she’s been locked away for years. When a rebel leader shows up, she has to decide whether to fight back, fall in love, and find her own strength in a broken world.</p>
    <p><strong>Review:</strong> This book is everything — intense, emotional, and beautifully written. I never got bored of it once and the poetic style pulls you in and the characters are so raw and real. If you love dark romance with a ton of feels and action, Shatter Me is a total must-read. </p>
  </div>
  <div class="review">
    <h2> ⚔️👑🔥 *Throne of Glass* by Sarah J. Maas</h2>
    <p><strong>Genre:</strong> Fantasy, Romance, Adventure</p>
    <p><strong>Rating:</strong> <span class="rating">★★☆☆☆</span></p>
    <p><strong>Summary:</strong> Celaena Sardothien, a deadly assassin, is offered a chance at freedom if she competes to become the king’s champion. But dark forces, political schemes, and unexpected alliances make the competition way more dangerous than she expected.</p>
    <p><strong>Review:</strong> Honestly, I struggled with this one. The story felt dragged out, and the characters didn’t really grab me. There’s action and romance, but it didn’t click for me like I hoped. Might be better if you love slow-burn fantasy, but I wasn’t feeling it. </p>
  </div>
  <div class="review">
    <h2> 🔴👑⚔️ *Red Queen* by Victoria Aveyard</h2>
    <p><strong>Genre:</strong>  Fantasy, Dystopian, Romance</p>
    <p><strong>Rating:</strong> <span class="rating">★☆☆☆☆</span></p>
    <p><strong>Summary:</strong> In a world where magic is real and dangerous, Red Queen is a story of a girl who must fight to survive in a world where magic is forbidden. She must navigate the dangerous world of magic and the political intrigue that surrounds it.</p>
    <p><strong>Review:</strong> I feel like this book was a letdown for me. It was really boring in the beginning, and the story didn’t grab my attention. The characters didn’t click at all, so I couldn’t get into it. Definitely not one I’d recommend.</p>
  </div>
  <div class="review">
    <h2> 🕵️‍♀️🔍🗂️ *Good girls guide to murder* by Holly Jackson</h2>
    <p><strong>Genre:</strong> Mystery, Thriller</p>
    <p><strong>Rating:</strong> <span class="rating">★★★★★</span></p>
    <p><strong>Summary:</strong> A high school student, Pip, decides to investigate a closed murder case for her senior project. As she digs deeper, she uncovers secrets and twists that make her question everything about the town, the victim, and the accused. It’s a thrilling mystery full of suspense, clever clues, and unexpected turns.</p>
    <p><strong>Review:</strong> Wait this book is so good. I love the mystery and the twists. It was so worth the hype and I would definitely recommend this book to anyone who loves mystery and thriller. </p>
  </div>
  <div class="review">
    <h2>  🖤💰🔮 *Six of crows* by Leigh Bardugo</h2>
    <p><strong>Genre:</strong> Fantasy, Heist, Adventure</p>
    <p><strong>Rating:</strong> <span class="rating">★★★★☆</span></p>
    <p><strong>Summary:</strong> Kaz Brekker is a clever and ruthless criminal mastermind who leads a gang in the dangerous city of Ketterdam. When he’s hired to pull off a deadly heist to steal a powerful prisoner from a heavily guarded fortress, he dives into a world of magic, politics, and betrayal. The mission is risky, and Kaz must rely on his crew’s skills to survive and succeed.</p>
  <p><strong>Review:</strong> This book was seriously awesome — lots of cool action and plot twists that kept me interested. A couple parts dragged a little, but the characters were great and the story was super fun overall. Definitely worth checking out!</p>
  </div>
  <div class="review">
    <h2> 🌹🗡️🔥 *A Court of Thorns and Roses* by Sarah J. Maas</h2>
    <p><strong>Genre:</strong> Fantasy, Romance, Adventure</p>
    <p><strong>Rating:</strong> <span class="rating">★★★★☆</span></p>
    <p><strong>Summary:</strong> Feyre, a mortal huntress, is taken to the magical and dangerous faerie lands of the Night Court. As she navigates its secrets and political schemes, she discovers unexpected love and faces challenges that test her courage and heart.</p>
    <p><strong>Review:</strong> So this book was pretty awesome. Feyre’s story kept me hooked — there’s magic, drama, and some seriously steamy moments. The whole vibe of the court and the characters felt real, not cheesy at all. Definitely worth a read if you’re into fantasy with romance. I gave it 4 stars because it wasn’t perfect, but I still really liked it. </p>
  </div>
    <div class="review">
      <h2> 💔🔥🖤 *Twisted love* by Ana Huang</h2>
      <p><strong>Genre:</strong> Fantasy, Romance, Young Adult</p>
      <p><strong>Rating:</strong> <span class="rating">★★★☆☆</span></p>
      <p><strong>Summary:</strong> Ava Chen is a free-spirited photographer haunted by childhood nightmares. When her brother Josh leaves for a year, he asks his best friend Alex Volkov to look out for her. Alex is a brooding, successful CEO with a dark past and a no-emotions policy—but living next door to Ava changes everything. </p>
      <p><strong>Review:</strong> This book was kinda mid. Compared to all the other book in the twisted series, I feel like this wasn't that special. It had too much spice for me but if you are into that then you should read it. By the way, in all the twisted series, I feel like the third or second book are the best. </p>
    </div>
    <div class="review">
      <h2> 🐉⚔️❤️ *Fourth Wing* by Rebecca Yarros</h2>
      <p><strong>Genre:</strong> Fantasy, Romance, New Adult</p>
      <p><strong>Rating:</strong> <span class="rating">★★★★★</span></p>
      <p><strong>Summary:</strong> Violet is forced into a deadly war college for dragon riders. She’s fragile but smart—and she has to survive trials, rivalries, and possibly falling for her enemy.</p>
      <p><strong>Review:</strong> This book was similar to hunger games, but with dragons. It was really good and I would recommend it to anyone who loves fantasy and romance. </p>
    </div>
    <div class="review">
      <h2>🤥🔍💀 *One of Us Is Lying* by Karen M. McManus</h2>
      <p><strong>Genre:</strong> Mystery, Thriller, Young Adult</p>
      <p><strong>Rating:</strong> <span class="rating">★★★★☆</span></p>
      <p><strong>Summary:</strong> Four students are accused of murdering their classmate Simon during detention. But one of them is lying, and they all have secrets. As they navigate the school's strict rules and the media's scrutiny, they must unravel the truth before one of them takes the fall.</p>
      <p><strong>Review:</strong> This book was really good. It was like a mystery and it was not predictable at all. For me, when books, especially mystery, are predictable, it kinda makes me lose interest. But this book was really good and would strongly recommend to read, especially if you liked A Good Girl's Guide To Murder. </p>
    </div>
<div class="review">
  <h2> 🏹❤️🔥The hunger game* by Suzanna Collins</h2>
  <p><strong>Genre:</strong>Young adult, fantasy, Dystopian</p>
  <p><strong>Rating:</strong><span class="rating">★★★★★</span></p>
  <p><strong>Summary:</strong>16-year-old Katniss Everdeen volunteers to take her younger sister's place in the annual Hunger Games, a televised fight to the death in a dystopian nation called Panem.</p>
  <p><strong>Review:</strong> This book was amazing, one of the classics, and I honeslty think that it's like one of the best starting book choices.</p>
</div>
    </div>

  <script>
    function filterReviews() {
      const input = document.getElementById("search").value.toLowerCase();
      const reviews = document.querySelectorAll(".review");

      reviews.forEach(review => {
        const text = review.textContent.toLowerCase();
        review.style.display = text.includes(input) ? "block" : "none";
      });
    }
  </script>

</body>
</html>
