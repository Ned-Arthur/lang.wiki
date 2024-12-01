The factorial function can be implemented either with a loop or with recursion. Both are possible in this language.
## Loop
This example is `prog2` in the repo.
```
int factorial ( int n )
    r = 1
    while n 0 >
        r = r n *
        n = n 1 -
    endwhile
    return r
endfunc

input num

ans = factorial ( num )

print "Answer is:"
print ans
```
## Recursion
This is `prog3` in the repo.
```
int factorial ( int n )
    if n 0 ==
        return 1
    else
        res = factorial ( n 1 - )
        return n res *
    endif
endfunc

input num

ans = factorial ( num )

print "Answer is:"
print ans
```