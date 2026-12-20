# Word-Ladder
Word Ladder 
class Solution(object):
    def findLadders(self, beginWord, endWord, wordList):
        from collections import defaultdict, deque
        wordSet = set(wordList)
        if endWord not in wordSet:
            return []
        parents = defaultdict(list)
        level = {beginWord}
        visited = {beginWord}
        found = False
        while level and not found:
            next_level = set()
            for word in level:
                for i in range(len(word)):
                    for c in 'abcdefghijklmnopqrstuvwxyz':
                        nxt = word[:i] + c + word[i + 1:]
                        if nxt in wordSet and nxt not in visited:
                            next_level.add(nxt)
                            parents[nxt].append(word)
                            if nxt == endWord:
                                found = True
            visited |= next_level
            level = next_level
        if not found:
            return []
        res = []
        def dfs(word, path):
            if word == beginWord:
                res.append([beginWord] + path[::-1])
                return
            for p in parents[word]:
                dfs(p, path + [word])
        dfs(endWord, [])
        return res