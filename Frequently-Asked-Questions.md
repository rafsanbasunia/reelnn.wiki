
## 1. What is **reelnn**?

**reelnn** (pronounced *reel-inn*) is a full-stack entertainment web application that lets users stream and access videos **directly from Telegram** 📲. You don’t need separate storage for your content — just upload videos to your channel, and let **reelnn** work its magic ✨.

---

## 2. How do I deploy?

**reelnn** has two parts:

* 🖥️ **Frontend**
* ⚙️ **Backend**

### 🧪 Frontend:

You can deploy the frontend using **[[Vercel](https://vercel.com/)](https://vercel.com/)** or **Cloudflare Pages**.
**Recommendation:** Use **Vercel** — it’s the best PaaS for **Next.js** apps.

### 🔧 Backend:

The backend is a Python application that:

* Runs your Telegram bot using **Pyrogram** 🤖
* Serves a lightweight API using **FastAPI** 🧩

#### 📦 Where to deploy?

* You can use a PaaS like **Heroku** or **Render**.
* For advanced users, **VPS deployment** works too — but you’ll need to set up an **Nginx server** or use **Cloudflare tunneling** to enable HTTPS (`BACKEND_URL`) for the frontend to work properly.

---

## 3. I’ve deployed both. Now what?

🎉 **Congrats!** Head over to your deployed frontend in the browser.
You’ll likely see an empty homepage — that’s normal.

✅ You should also see a “**Bot Started**” message in your `LOGS_CHAT`.

🎥 Now, go to your media channel and **upload a movie or show** to get things going!

---

## 4. Where to upload movies/shows?

**reelnn** needs 3 types of chat/channel IDs.
If you’re wondering where to upload your content — it’s the `AUTH_CHAT`. 🔑

### Here's what each chat does:

* `📥 AUTH_CHAT`:
  This is your **primary upload group/channel**. Add your bot here and upload your media. This is the **heart** of your website ❤️.

* `📢 POST_CHAT`:
  This is a **public channel**. The bot will post updates here with **beautiful posters and media info** pulled from TMDB 🖼️.

* `🛠️ LOGS_CHAT`:
  This is a **private log group**. The bot will send error/debug messages here. Keep it admin-only 🔒.

---

## 5. I’m uploading files, but some give errors — why?

That’s **completely normal** ✅
**reelnn** uses **TMDB** to fetch metadata. If TMDB doesn’t recognize the movie/show, it **won’t be added** to your site.

> 🔮 *Future Plan:* I want to add **IMDb support**, but their new paid API makes it difficult for open-source projects 💸.

🧑‍💻 If you encounter a **different error**, please send it to the **discussion group** — reelnn is still in **beta**, so bugs are expected 🐞.

---

## 6. Streaming or Downloading Issues?

Streaming can be unstable due to **Telegram Bot API** limits.
If your site gets too much traffic or users stream heavily, the bot may hit the dreaded:

⚠️ **"HOLY FLOODWAIT" error** ⚠️
This causes **all streaming and downloads to freeze** temporarily. ( Downloading from telegram still works )

### 💡 Solution (Workaround):

Some brilliant minds (see credits in the README 🙌) found a workaround:

* ✅ **Create multiple bots**
* ✅ Add each one to your `AUTH_CHAT` group/channel
* ✅ Promote them as **admins**
* ✅ Add their tokens to the `MULTI_TOKENS` variable

These bots **share the load** and reduce the chances of floodwait errors 🧠.

> ⚠️ This is **not a permanent fix**, just a clever workaround.
> **reelnn** is designed for **small-scale use** — like with friends and family 👨‍👩‍👧‍👦 — so this method is usually sufficient.

## 6. Fix Search

reelnn uses MongoDB `Atlas Search` to get search results. To show search results, you have to create an index for both movies and shows. Follow these steps to create atlas search index:

### Movie Search Index

- 1. Open MongoDB Atlas Dashboard and open your cluster.
- 2. Select Atlas Search ( On Left Menu ).
- 3. Click Create Search Index.
- 4. Select Atlas Search
- 5. Type `movies` in the **Index Name**.
- 6. Expand `movies_db` and select movies
- 7. Select JSON Editor for Configuration Method
- 8. Click Next
- 9. Copy and Paste the bellow code and click Next to Create Search Index:
```json
{
  "analyzer": "lucene.english",
  "searchAnalyzer": "lucene.english",
  "mappings": {
    "dynamic": false,
    "fields": {
      "title": {
        "analyzer": "lucene.english",
        "type": "string"
      }
    }
  },
  "storedSource": {
    "include": [
      "mid",
      "title",
      "poster_path",
      "release_date",
      "vote_count",
      "vote_average"
    ]
  }
}
```

### Shows Search Index

- 1. Open MongoDB Atlas Dashboard and open your cluster.
- 2. Select Atlas Search ( On Left Menu ).
- 3. Click Create Search Index.
- 4. Select Atlas Search
- 5. Type `shows` in the **Index Name**.
- 6. Expand `shows_db` and select shows
- 7. Select JSON Editor for Configuration Method
- 8. Click Next
- 9. Copy and Paste the bellow code and click Next to Create Search Index:
```json
{
  "analyzer": "lucene.english",
  "searchAnalyzer": "lucene.english",
  "mappings": {
    "dynamic": false,
    "fields": {
      "title": {
        "analyzer": "lucene.english",
        "type": "string"
      }
    }
  },
  "storedSource": {
    "include": [
      "sid",
      "title",
      "poster_path",
      "release_date",
      "vote_count",
      "vote_average"
    ]
  }
}
```