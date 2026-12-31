<!--
Copyright (c) Meta Platforms, Inc. and affiliates.
All rights reserved.

This source code is licensed under the license found in the
LICENSE file in the root directory of this source tree.
-->

# Brain2Qwerty

Decoding Sentences from Non-Invasive Recordings of the Brain.

<p align="center">
  <img src="resources/comm_hero_clean.gif" alt="A participant types in an MEG scanner; Brain2Qwerty reconstructs the sentence from brain activity." width="100%">
</p>

## Documentation
- [Project website](https://facebookresearch.github.io/brain2qwerty/)
- [Meta blog](https://ai.meta.com/blog/brain2qwerty-brain-ai-human-communication/)

## Publications
- [*Non-invasive decoding of typed sentences from human brain activity*](https://www.nature.com/articles/s41593-026-02303-2) (Nature Neuroscience, 2026).

- [*Accurate Decoding of Natural Sentences from Non-Invasive Brain Recordings*](https://facebookresearch.github.io/brain2qwerty/assets/brain2qwerty_v2.pdf) (preprint, 2026).

## Code
- [brain2qwerty_v1/](brain2qwerty_v1/)
- [brain2qwerty_v2/](brain2qwerty_v2/)

## Infrastructure
- [NeuralSet](https://github.com/facebookresearch/neuroai/tree/main/neuralset-repo)
- [NeuralTrain](https://github.com/facebookresearch/neuroai/tree/main/neuraltrain-repo)

## License
The code is released under [CC BY-NC 4.0](LICENSE). 


## Data
- Brain2Qwerty v1: https://huggingface.co/datasets/bcbl190626/SpanishBCBL
- Brain2Qwerty v2: under embargo until the paper acceptation.

The datasets are collected by and belong to the [BCBL — Basque Center on Cognition, Brain and Language](https://www.bcbl.eu/).



## Performance: Avoiding N+1

The #1 performance issue we see — here's how to prevent it.

### ❌ Bad (N+1)
```java
List<User> users = userRepo.findAll();
for (User u : users) {
    List<Post> posts = postRepo.findByUserId(u.getId());  // N queries!
}
```

### ✅ Good (JOIN FETCH)
```java
@EntityGraph(attributePaths = {"posts"})
List<User> users = userRepo.findAllWithPosts();
```

### ✅ Good (Batch query)
```java
List<String> ids = users.stream().map(User::getId).toList();
Map<String, List<Post>> postsByUser = postRepo.findByUserIdIn(ids)
    .stream().collect(groupingBy(Post::getUserId));
```

### Detect N+1 in dev
Enable Hibernate statistics and watch for `PrepareStatement` count exceeding expected.
We also have an `@NPlusOneDetector` aspect — look for it in `dev` profile logs.
