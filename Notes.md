# Main Goals

* Try to understand why `sqrt(mean)` seems to work. Try to see why 16-bit hashes break; look into 24-bit hashes. Look into modulo hash table sizes.
  * Study statistics properly.
* Port JS tests to C. Build on this concept of finding edge cases that break certain hashes.
* Deeply test a hash function without changing its initial seed. (Prevent "Bad Seeds" from affecting our results)
* Develop ways to compare one _slightly different_ hash function to another.


# Simple Questions

In the year 1981, this hash function was put into Gosling's Emacs:

```c
hash *= 33; hash += nextChar;
```

Seven years later, in 1988, this hash function was put into K&R C, 2nd Edition:

```c
hash *= 31; hash += nextChar;
```

The only difference? One preferred 33 as the multiplier, while others preferred 31. A debate that seemingly never got resolved.

31 is a prime number, while 33 is not. Some might argue that primes magically perform better, but I'm not convinced.

And so, the real question is this: which one is _actually_ better?

****

What I do know, is that both are quite weak hash functions. But giving credit to context, they probably struck a balance between performance and efficiency in hash tables on limited hardware like the PDP-10 or 68000-based machines.

Performing the multiplication of 32 would be implemented using 5 left shifts. It should be noted that each subsequent bit shift takes some amount of additional CPU cycles. And from that, to achieve a multiplication of 31 or 33, a single addition or subtraction of the multiplied term is performed.

I strongly consider `hash << 7` to be a massive improvement over `hash << 5`, but that's getting ahead of myself.

****

One clue that may help us, is to actually look at the context in which the hash functions were used.

Most importantly, it appears that the hash result is made to fit a hash table's size by using the modulo operation. So if the hash is 404,117,934 but the hash table size is 100, then the final hash that gets used in the table is 34.

I rejected this idea, because such an operation must certainly result in increased collisions. But a 32-bit hash function would otherwise require 4 GiB of memory to be able to fit all possible 32-bit hashes, so maybe there is some wisdom in not rejecting the old ways.



****

# For later (similar question)

Given this hash function:

```c
hash += nextChar; hash *= 129; 
```


And this one:

```c
hash ^= nextChar; hash *= 129; 
```

Can we objectively find out which is generally superior?

Note that this is equivalent to the `hash += hash << 7` mentioned earlier.