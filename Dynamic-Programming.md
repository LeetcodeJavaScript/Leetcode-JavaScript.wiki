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