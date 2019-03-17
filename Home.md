Welcome to the learnToBeAComputerScientist wiki!

I am slowly adding resources that I have found useful on my journey into code so far.
Write to theodor.port@gmx.de to add to the list or if you have any questions. As a general advice, digging deep into other people's source code, _learning by doing_ and reading through documentations/white papers are probably the most effective ways to progress. 

## **Blockchain related:**

### Ethereum:

- Yellow Paper: https://ethereum.github.io/yellowpaper/paper.pdf 
- White Paper: https://github.com/ethereum/wiki/wiki/White-Paper
- Libraries: https://blog.aragon.one/library-driven-development-in-solidity-2bebcaf88736
- Events: https://media.consensys.net/technical-introduction-to-events-and-logs-in-ethereum-a074d65dd61e
- Smart Contract Best Practices: https://consensys.github.io/smart-contract-best-practices/
- Understanding the Ethereum Merkle-Patricia tree (trie), a data structure similar to radix tree, used to store transactions, state, receipts https://easythereentropy.wordpress.com/2014/06/04/understanding-the-ethereum-trie/ https://blog.ethereum.org/2015/11/15/merkling-in-ethereum/  https://github.com/ethereum/wiki/wiki/Patricia-Tree
- Full Stack Dapp tutorial using Truffle Framework: https://medium.com/@mvmurthy/full-stack-hello-world-voting-ethereum-dapp-tutorial-part-1-40d2d0d807c2
- Creating Raw Transactions: https://medium.com/blockchain-musings/how-to-create-raw-transactions-in-ethereum-part-1-1df91abdba7c
- The Verifier's dilemma (why can't we simply increase the block size for scalability?) https://eprint.iacr.org/2015/702.pdf
- TrueBit (Allowing for verified, complex computations given miners with limited computing power) https://people.cs.uchicago.edu/~teutsch/papers/truebit.pdf

### Bitcoin:

- White Paper: https://bitcoin.org/bitcoin.pdf
- Lightning Network: https://bitcoinmagazine.com/articles/understanding-the-lightning-network-part-building-a-bidirectional-payment-channel-1464710791/
- Developer Guide: https://bitcoin.org/en/developer-guide#p2sh-scripts
- Working with raw transactions: http://www.righto.com/2014/02/bitcoins-hard-way-using-raw-bitcoin.html
- Books:
  * "Mastering Bitcoin" [Antonopoulos]


## **Algorithms**

- Cool algorithms to implement: https://www.quora.com/Which-are-the-10-algorithms-every-computer-science-student-must-implement-at-least-once-in-life

## **Databases**

- SQL vs NoSQL https://blog.timescale.com/why-sql-beating-nosql-what-this-means-for-future-of-data-time-series-database-348b777b847a
- Transaction isolation in SQL https://begriffs.com/posts/2017-08-01-practical-guide-sql-isolation.html

## **Machine Learning**

- Neural networks and deep learning: http://neuralnetworksanddeeplearning.com/chap1.html (really really good introduction)
- Books:
  * "Hands on Machine Learning with Scikit Lean and TensorFlow" [Géron]

## **Cryptography Engineering**

- Cool Blog: https://www.schneier.com/
- Quick Primer on elliptic curves https://blog.cloudflare.com/a-relatively-easy-to-understand-primer-on-elliptic-curve-cryptography/
- Proof of fundamental theorem of arithmetic https://gowers.wordpress.com/2011/11/18/proving-the-fundamental-theorem-of-arithmetic/
- Books:
  * "Cryptography Engineering, Design Principles and Practical Applications" [Ferguson, Schneier, Kohno]
  * "Cryptography: An Introduction" [Smart] (more technical)

## **C++**

- Intro to C++ with examples: https://www.doc.ic.ac.uk/~wjk/C++Intro/index.html
- See the sudoku_solver, enigma_machine, chess repositories for object oriented design tasks
- See Cpp_revision repository after finishing the above
- Library linking with g++ https://homepages.inf.ed.ac.uk/imurray2/compnotes/library_linking.txt
- Forward declare vs #include http://www.cplusplus.com/forum/articles/10627/
- Multiple and Virtual Inheritance https://web.archive.org/web/20160413064252/http://www.phpcompiler.org/articles/virtualinheritance.html
- Compiler optimisations 
  * [PART 1] https://msdn.microsoft.com/en-us/magazine/dn904673.aspx
  * [PART 2] https://msdn.microsoft.com/en-us/magazine/dn973015.aspx
- Bit twiddling hacks: http://www.graphics.stanford.edu/~seander/bithacks.html
- Books: 
  * "Problem Solving with C++" [Savitch] (For beginners)
  * "Effective C++" [Meyers]
  * "More Effective C++" [Meyers]
  * "Effective Modern C++" [Meyers]

## **JavaScript**
- Avoiding Callback hell http://callbackhell.com/
- Closures http://javascriptissexy.com/understand-javascript-closures-with-ease/
- Books: 
  * "Learning JavaScript" [Brown]
  * "JavaScript: The good parts" [Crockford]

## **Java**

- Well written articles on all things java https://www.javaworld.com/category/learn-java/
- Java EE tutorial https://docs.oracle.com/javaee/7/tutorial/
- Spring framework https://docs.spring.io/spring/docs/current/spring-framework-reference/
- Spring Boot 
  * https://www.springboottutorial.com/introduction-to-spring-boot-for-beginners
  * https://stormpath.com/blog/spring-boot-default-starters
  * https://stormpath.com/blog/spring-boot-dependency-injection
    [If you are confused like I was, "@Autowired" is optional on constructor based DI since Boot 1.4, Spring will autowire the constructor arguments automatically without you having to tell it anything, if it's a container managed bean of course] 
  * https://docs.spring.io/spring-boot/docs/current/reference/html/
- Streams https://winterbe.com/posts/2014/07/31/java8-stream-tutorial-examples/

## **Python**

- Pip (Python's package manager) and virtualenv https://www.dabapps.com/blog/introduction-to-pip-and-virtualenv-python/

## **Distributed Computing**

- Intro to distributed systems http://book.mixu.net/distsys/
- Tips for distributed systems beginners: https://www.somethingsimilar.com/2013/01/14/notes-on-distributed-systems-for-young-bloods/
- 8 fallacies of distributed computing http://www.rgoarchitects.com/Files/fallacies.pdf
- You can't sacrifice partition tolerance https://codahale.com/you-cant-sacrifice-partition-tolerance/
- Please stop calling databases CP or AP http://martin.kleppmann.com/2015/05/11/please-stop-calling-databases-cp-or-ap.html

## **Version Control**

- Best git resource https://git-scm.com/book/en/v2

## **Linux**

- 101 Linux Hacks https://linux.101hacks.com/

## **Design Patterns**

- Reactive Programming

  * Amazing tutorial on streams and reactive programming https://gist.github.com/staltz/868e7e9bc2a7b8c1f754

- Monads:
  * (Not completely correct but good starting point) Using Haskell examples https://steven741.github.io/posts/2018-07-28-haskell-tutorial-1.html
  * Why do we need them? https://stackoverflow.com/questions/28139259/why-do-we-need-monads
  * Using Java examples https://medium.com/@afcastano/monads-for-java-developers-part-1-the-optional-monad-aa6e797b8a6e

## **Other**

- The Halting Problem (why can't we check whether a program will run forever before executing it?) http://www.cgl.uwaterloo.ca/csk/halt/
- How a super tiny compiler could work https://github.com/jamiebuilds/the-super-tiny-compiler
- API design https://apiguide.readthedocs.io/en/latest/build_and_publish
- TCP/IP addressing https://support.microsoft.com/en-us/help/164015/understanding-tcp-ip-addressing-and-subnetting-basics
- SSL https://www.digicert.com/ssl/
- Guide to SQL transaction isolation https://begriffs.com/posts/2017-08-01-practical-guide-sql-isolation.html
- Books:
  * "Clean Code: A Handbook of Agile Software Craftsmanship" [Martin]

## **[not cs] Effective Altruism**

- The why and how of effective altruism https://www.ted.com/talks/peter_singer_the_why_and_how_of_effective_altruism
- Introduction to effective altruism https://www.effectivealtruism.org/articles/introduction-to-effective-altruism/
- How can we do the most good for the world? https://www.ted.com/talks/will_macaskill_how_can_we_do_the_most_good_for_the_world
- Take the pledge:) https://app.effectivealtruism.org/pledge
- How it works https://app.effectivealtruism.org/funds

