# Design Recommendation Engine

## Table of Contents
- [Naive Approach](#naive-approach)
- [Content-Based Filtering](#ml-approach-1-content-based-filtering-exploitation)
- [Collaborative Filtering](#ml-approach-2-collaborative-filtering-exploration)
- [Serving Recommendations](#serving-recommendations)
- [Proactive Refresh](#serving-recommendations-and-triggering-a-proactive-refresh)
- [Similar Systems](#similar-systems)

## Naive Approach

Recommend the most popular items. This approach has several limitations:
- The most popular items are the same for everyone.
- There is no personalization.
- It might recommend an item the user already bought, an item outside their budget, or an irrelevant item.

## ML Approach 1: Content-Based Filtering (Exploitation)

The goal is to show products similar to the ones a user has viewed or purchased. This approach can also be extended to videos, songs, and searches. It works well for niche use cases such as recommending similar books, songs, videos, or creators.

### How It Works

Cluster content so that similar items are close together. When a user views, watches, reads, or consumes an item, select a few nearby items from the same cluster for the recommendation section.

![alt text](image-1.png)

Recommendations can be fetched from the recommendation service when a user makes a transaction or visits a product page.

![alt text](image-2.png)

### Measuring Similarity

Represent each product as a vector in an `n`-dimensional space, where dimensions represent features such as tokens, price, and category.

![alt text](image-3.png)

Two products are similar when the angle between their vectors is small; their cosine similarity approaches `1`. Other distance measures, such as Euclidean distance, can also quantify similarity.

## ML Approach 2: Collaborative Filtering (Exploration)

Collaborative filtering finds similar users and recommends items that those users bought. For example:

```text
A bought an iPhone
A is similar to B
Recommend an iPhone to B
```

The core idea is to identify which missing edges in the user-item graph have the highest probability of occurring.

![alt text](image-4.png)

Unlike recommending similar items, collaborative filtering supports exploration. It can suggest new books, shows, articles, and products.

### How It Works

- Cluster users based on signals such as product purchase history and location.
- Replicate purchase history into another storage system.
- Train a model and make predictions.

![alt text](image-5.png)

Here, users are clustered. Order history can be used to determine whether two users are similar.

### Query Candidate Users

- Pick a few users from the cluster at random.
- Pick the top `n` users most similar to a particular user.
- If the cluster is small, pick all users in it.

### Query Candidate Items

For each candidate user, find items they purchased that user A did not. This can be implemented as a graph query.

### Predict and Rank

For each candidate item, predict how interesting the user might find it (a product rating), based on how similar the users are. If users `u` and `v` are very similar, they are expected to give similar ratings.

Sort predictions in descending order to build the ranking.

## Serving Recommendations

Store recommendations in a simple key-value database:

```text
{user_id: [product1, product2, product3]}
```

A scoring and ranking job runs on top of the graph database to generate recommendations for each user, as described above.

![alt text](image-6.png)

## Serving Recommendations and Triggering a Proactive Refresh

Recommendations can be regenerated when a user exhausts them. The frontend can send an event to Kafka to trigger this refresh.

![alt text](image-7.png)

## Similar Systems

























