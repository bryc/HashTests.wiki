# Temp stuff

## Weird stuff

I'm attempting to look for a consistent and efficient way of generating hash inputs...

I had no luck with generating 4 random bytes.. a lot of hashes somehow exploit it and avoid collisions. Then I came up with this that seemed to avoid the issue, but it's got weird side effects.

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <math.h>

unsigned (*hash)(unsigned char *c, int len);

unsigned x = 0xaaf00f55;
unsigned next(void) {
    x += 0x9e3779b9;
    unsigned z = x;
    z ^= z >> 16;
    z *= 0x21f0aaad; z ^= z >> 15;
    z *= 0x735a2d97; z ^= z >> 15;
    return z;
}





// Hash function to test
unsigned hash0(unsigned char *c, int len) {
unsigned i, h;
for(h=0x811c9dc5, i=0; i < len; i++) {
    h ^= c[i];
    h *= 16777619;
}
return h;
}





char *hashBox;

int getCollisions() {
    memset(hashBox, 0, 4294967296*sizeof(char)); //clear

    // Read lines, calc hashes, find collisions
    double n, collisions = 0;
    unsigned char arr[16] = {0};
   
    for(n = 0; n < 3000000; n++) {
        next();

        arr[0  +  (x &   3)      ] = (x >> 24);
        arr[4  + ((x &  12) >> 2)] = (x >> 16);
        arr[8  + ((x &  48) >> 4)] = (x >>  8);
        arr[12 + ((x & 192) >> 6)] = (x);

        unsigned hval = hash( arr, sizeof(arr) );
        if(hashBox[hval] == 1) collisions++;
        hashBox[hval] = 1;
    }

    // Calc standard deviation, z-score, etc.
    double mean = (n*n - n) / 8589934592,
    sd = sqrt(mean),
    score = (collisions - mean) / sd;
    
    // Print result of collision test
    printf("%5.0f, %5.0f, ", mean, collisions);
    double scoreAbs = fabs(score);
         if(scoreAbs >= 4.5) printf("\x1b[30m\x1b[41m");
    else if(scoreAbs >= 3.7) printf("\x1b[31m");
    else if(scoreAbs >= 2.9) printf("\x1b[33m");
    else if(scoreAbs >= 2.6) printf("\x1b[93m");
    else if(scoreAbs >= 2.1) printf("\x1b[36m");
    else printf("\x1b[32m");
    char scoreStr[12]; sprintf(scoreStr, "%.12f", score);
    printf("%.12s\x1b[0m (%.0f) \n", scoreStr,  n);
}

int main(int argc, char *argv[]) {
    hashBox = (char *)malloc(4294967296*sizeof(char));
    
    for(int i = 0; i < 88; i++) {
        hash = &hash0; getCollisions();
    }

    return 0;
}

```




## Modification of BasicCollisionTest.c

I modified [BasicCollisionTest.c](https://github.com/bryc/HashTests/blob/main/c/BasicCollisionTest.c) to dynamically allocate each line in memory instead of streaming it like the original does.

Problem with this is that I appear to need to use a fixed string length, and 999 * 22 million is a bit untenable, so I ultimately erased the handful of lines that were greater than 90 chars long, which allowed for a smaller maximum string length.

It still takes longer now to allocate the strings into memory before processing.

But the idea is that we can potentially write an algorithm to randomly pick a sequence of strings to dynamically build as many reproducibl sample sizes as possible. Of course this is going to require a dynamic hash table lookup for determining duplicate random numbers. In essence we have to keep track of all the random numbers we roll, between 0 and 22 million, and re-roll if that number exists in a table... so, a lot of work! But I'm no expert in C.

So I'm 'archiving' this stable version of this code in the Wiki rather than the repo, temporarily.

Also big up to these commands `wc -L *.txt` and `grep ".\{88\}" *.txt` for helping me identify excessively long lines in millions-long txt files.


```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <math.h>

char** lines;
char* hashBox;

// Hash function to test
unsigned hash(unsigned char *c) {
    unsigned h;
for(h = 1; *c != '\n'; c++)
  h += (h << 7) + (h >> 27) ^ *c;
    return h;
}

int getCollisions(char *fPath, int lineCount) {
    FILE* file = fopen(fPath, "r");
    // Allocate pointers for line strings
    lines = malloc(lineCount * sizeof(char*));
    for(int i = 0; i < lineCount; i++) {
        lines[i] = malloc(90 * sizeof(char));
        fgets(lines[i], 90, file);
    }
    fclose(file);

    int ofs = 0;
    for(int j = 0; j < 100; j++) {
        // Read lines, calc hashes, find collisions
        memset(hashBox, 0, 4294967296 * sizeof(char)); // reset
        int collisions = 0;
        double n = 0;
        for(int i = 0 + ofs; i < (230000 + ofs); i++) {
            unsigned hval = hash(lines[i]); n++;
            if(hashBox[hval] == 1) collisions++;
            hashBox[hval] = 1;
        } ofs += 230000;

        // Calc standard deviation, z-score, etc.
        double mean = (n*n - n) / 8589934592;
        double sd = sqrt(mean);
        double score = (collisions - mean) / sd;
        
        // Print result of collision test
        printf("%5.0f, %5d, ", mean, collisions);
        double scoreAbs = fabs(score);
             if(scoreAbs >= 4.5) printf("\x1b[30m\x1b[41m");
        else if(scoreAbs >= 3.7) printf("\x1b[31m");
        else if(scoreAbs >= 2.9) printf("\x1b[33m");
        else if(scoreAbs >= 2.6) printf("\x1b[93m");
        else if(scoreAbs >= 2.1) printf("\x1b[36m");
        else printf("\x1b[32m");
        char scoreStr[12]; sprintf(scoreStr, "%.12f", score);
        printf("%.12s\x1b[0m %s (%.0f) \n", scoreStr, &fPath[5], n);
    }
    for(int i = 0; i < lineCount; i++) {free(lines[i]);}
    free(lines);
}

int main(int argc, char *argv[]) {
    hashBox = (char *)malloc(4294967296 * sizeof(char));
    
    for(int i = 0; i < 1; i++) {
        getCollisions("data/ass.txt", 23167219);
        printf("We done\n");
        exit(0);
        getCollisions("data/words_466k.txt", 466550);
        getCollisions("data/words_616k.txt", 616057);
        getCollisions("data/words_1517k.txt", 1516998);
        getCollisions("data/words_5446k.txt", 5446730);
        getCollisions("data/usernames_624k.txt", 624370);
        getCollisions("data/usernames_8295k.txt", 8295419);
        getCollisions("data/passwords_1000k.txt", 1044697);
        getCollisions("data/passwords_1470k.txt", 1470579);
        getCollisions("data/passwords_1600k.txt", 1652877);
        getCollisions("data/passwords_3989k.txt", 3989260);
        getCollisions("data/passwords_5189k.txt", 5189402);
        getCollisions("data/domains_1000k.txt", 1000000);
    }
    return 0;
}
```