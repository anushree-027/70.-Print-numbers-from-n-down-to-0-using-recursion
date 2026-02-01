# 70.-Print-numbers-from-n-down-to-0-using-recursion
def print_till_zero(n):
    if n < 0:
        return
    print(n)
    print_till_zero(n - 1)

print_till_zero(8)
