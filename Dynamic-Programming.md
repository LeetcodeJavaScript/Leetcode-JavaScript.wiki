## Keep O(1) previous states

### https://leetcode.com/problems/climbing-stairs/
```js
function climbStairs(n) {
    let prev = 0;
    let curr = 1;
    
    while (n--) {
        [curr, prev] = [curr + prev, curr];
    }
    
    return curr;
}
```

### https://leetcode.com/problems/house-robber/
```js
function rob(nums) {
    let prev = 0;
    let curr = 0;
    
    nums.map((v, i) => [curr, prev] = [Math.max(curr, prev + v), curr]);
    
    return curr;
}
```

## Keep O(n) previous states
### https://leetcode.com/problems/unique-binary-search-trees/
```js
function numTrees(n) {
    const res = Array(n + 1).fill(0).fill(1, 0, 1);
    
    for (let i = 1; i <= n; i++) {
        for (let j = 1; j <= i; j++) {
            res[i] += res[j - 1] * res[i - j];
        }
    }
    
    return res[n];
}
```