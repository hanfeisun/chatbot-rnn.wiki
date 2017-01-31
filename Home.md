官方文档在此：https://github.com/reddit/reddit/wiki/JSON

一个comment的JSON对象是这样的

```
[
  {
    "score_hidden": false,
    // 是否隐藏『点赞』数，似乎没什么用，详见下面链接
    // https://www.reddit.com/r/modnews/comments/1dd0xw/moderators_new_subreddit_feature_comment_scores/
    "name": "t1_cnas8zv",
    
    "link_id": "t3_2qyr1a",

    "body": "Most of us have some family members like this. *Most* of my family is like this. ",
    "downs": 0,
    // 踩： downvotes
    "created_utc": "1420070400",
    "score": 14,
    // upvotes - downvotes
    "author": "YoungModern",
    "distinguished": null,
    "id": "cnas8zv",
    "archived": false,
    "parent_id": "t3_2qyr1a",
    "subreddit": "exmormon",
    "author_flair_css_class": null,
    "author_flair_text": null,
    "gilded": 0,
    // gild类似于小额捐助，每次捐助4美元
    "retrieved_on": 1425124282,
    "ups": 14,
    // 点赞数 upvotes
    "controversiality": 0,
    // 争议性：0或1，1表示有争议 具体算法暂不清楚：https://www.reddit.com/r/redditdev/comments/29i58s/reddit_change_api_availability_controversiality/
    "subreddit_id": "t5_2r0gj",
    "edited": false
  }
]
```

