# AUTOMATA THEORY
- Automatas are mathematical models of computation.
	- Finite automaton (Text processing, compilers, hardware design)
	- Context-free grammar (Programming languages, AI)
---
### DETERMINISTIC FINITE AUTOMATON (DFA)
A DFA is a finite state machine model which accepts or rejects a string of regular languages. It's deterministic to the extent that for each state and input symbol, there is only one next state. 
$$M=(Q,\Sigma,\delta,q_0,F)$$
- $Q$: Finite non-empty set of states
- $\Sigma$: Input alphabet
- $\delta$: Transition function $(\delta:Q\times\Sigma\to Q)$
- $q_0$: The initial states $(q_0\in Q)$
- $F$: The accepting states $(F\subseteq Q)$
#### Transition function
The transition function $\delta:Q\times\Sigma\to Q$ is a function which gives a next state $p\in Q$ to a character $w\in\Sigma$ with its actual state $q\in Q$:
$$\delta(q,w)=p$$
#### Extended transition function
The extended transition function $\hat\delta:Q\times\Sigma^*\to Q$ process the whole string using recursively the transition function:
$$\hat\delta(q,\epsilon)=q,\qquad\hat\delta(q,wa)=\delta(\hat\delta(q,w),a)$$
$$w\in L(M)\iff\hat\delta(q_0,w)\in F$$
**Where:**
- $\Sigma^*$: is the set of all possibly string using the characters of the alphabet $\Sigma$
- $L(M)$: The set of accepted strings by the deterministic finite automaton $M$
