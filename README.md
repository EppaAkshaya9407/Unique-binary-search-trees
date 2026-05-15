# Unique-binary-search-trees
n = int(input("Enter number of nodes:"))
dp = [0] * (n + 1)
dp[0] = 1
if n >= 1:
    dp[1] = 1
for i in range(2, n + 1):
    for j in range(i):
        dp[i] += dp[j] * dp[i - j - 1]

print("The number of structurally unique BST's:", dp[n])
