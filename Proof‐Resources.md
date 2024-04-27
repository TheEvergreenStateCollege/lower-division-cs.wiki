# Proof Resources

A place to collect resources for writing proofs, and identities that you can prove and use.

## Identities

You can use these identities in your own proofs in this class without re-proving them.
I provide them below for completeness and to satisfy curiosity about why they are true.
If the challenge moves you, I invite you to verify them or even come up an alternative.

### Exponents

#### Notation / Definition 

We define the notation of $b^a$ to mean the base number $b$ multiplied by itself $a$ times.

$$ b^a \equiv \underbrace{b\cdot b \cdot b \cdots b}_{a \textrm{ times }} $$

#### Multiply Same Bases Adds the Exponents

$$ b^a \cdot b^c = b^{a+c} $$

Another way to state this is "The Product of Bases Raised to an Exponent is the Base Raised to the Sum of the Exponents"

This identity can be used to show that the product of two numbers $b^a$ and $b^c$ which are exponents of the same base $b$
can be expressed as that same base raised to a power which is the sum of the original exponents $a$ and $c$

#### Proof:

We will use two intermediate identities, one where we factor out a base $b$ and one where we multiply again by a base $b$.
Little theorems, or sub-theorems, are called `lemmas`.

##### Lemma 1: Factoring out a Base Decreases the Exponent by One

$$ b^a = b \cdot b^{a-1} $$

By induction. Let the statement $Q(a)$ mean the proposition above for a base $b$ and an exponent $a$.

The base case is $a=1$, so any base to the power $a-1 = 0$ is 1. We verify

$$ b^1 = b \cdot b^0 $$

$$ b = b $$

The inductive case is that for any $a > 1$, we assume that the identity $Q(a)$ holds.
If we substitute $a+1$ into the identity, we get

$$ b^{a+1} = b \cdot b^{a+1-1} $$

$$ b^{a+1} = b \cdot b^a $$

This is exactly the statement $Q(a+1)$, so the inductive case is satisfied. 

##### Lemma 2: Multiplying by a Base Increases the Exponent by One

$$ b \cdot b^a = b^{a+1} $$

By induction similar to the previous. We leave this as an exercise to the reader.

##### Original Theorem

Using the two Lemmas above, we now seek to prove the original identity by successively
factoring out the base $b$ from $b^a$ and multiply it "into" $b^c$.



## Books and Articles

* [McGraw-Hill: Guide to Writing Proofs](https://highered.mheducation.com/sites/dl/free/0073383090/299355/Rosen_SSG_Proofs.pdf)
* [How to Prove It](https://archive.org/details/how-to-prove-it-a-structured-approach-daniel-j.-velleman)