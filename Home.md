给小月半兔的脱贫指南

# 资源
https://soulmachine.gitbooks.io/algorithm-essentials/content/java/

# 流程

## init
```echo "# littlecode" >> README.md
git init
git add README.md
git commit -m "first commit"
git remote add origin https://github.com/little-chubby-bunny/littlecode.git
git push -u origin master
```

## feature branch (todo)
```
git checkout -b tag/leetcode#-description
git pull origin master # to sync with master
```

## check in (in progress)

```
git add files
git commit -m "xxxx"
git push -u origin tag/leetcode#-description
```
## create PR (交作业)
```
1. click "New pull request" button
2. Compare changes. base: master, compare: feature branch
```

## CR approval(检查作业)
`Code Review Comments`

# 重点
- word search 1,2 
- word break 1,2
- word ladder 1,2 
- Longest Increasing Subsequence 
- sort color
- LRU，insert & delete in O(1)
- rob house 1, 2, 3 
- 2,3,4sum 这种题要达到闭眼秒杀的程度
- min/max heap 
- bucket sort 
- topological sort 
- binary pre/in/post/level traversal 
- combination/permutation 这种东西要做梦都梦到