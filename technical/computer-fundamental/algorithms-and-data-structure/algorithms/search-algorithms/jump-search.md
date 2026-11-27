# Idea

- Like [[binary-search|Binary search]], [[jump-search|Jump search]] is a searching algorithm for sorted arrays.
- Check fewer elements than [[linear-search|Linear search]] by jumping ahead by fixed steps.
- The best step size is $\sqrt{n}$

# Advantages

- In some situation, jump search is better than binary search because we can traverse back only once.

# Time complexity

- $O(\sqrt{n})$

# Coding

![](/image/pasted-image-20220312103116.png)
