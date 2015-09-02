Euclid's formula[1] is a fundamental formula for generating Pythagorean triples given an arbitrary pair of positive integers m and n with m > n. The formula states that the integers

```
a = m^2 - n^2
b = 2mn
c = m^2 + n^2 
```

-- via https://en.wikipedia.org/wiki/Pythagorean_triple#Generating_a_triple

### Solving for m, given a sum

```
a + b + c = 2(m^2) + 2mn
a + b + c <= sum
2(m^2) + 2mn <= sum
2(m^2) + 2(m^2) <= sum // substitute m > n
4(m^2) <= sum
m^2 <= sum/4
m <= Math.sqrt(sum)/2
```
