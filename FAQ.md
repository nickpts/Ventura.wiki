### What is Ventura?
It's a pseudo-random number generator.

### You wrote your own PRNG?
Err... no. That would be re-inventing the wheel and probably in a bad way.  

### So is it based on an existing algorithm?
Entirely. Ventura is an implementation of Fortuna, the PRNG described in Chapter 9 of [Cryptography Engineering](https://www.schneier.com/books/cryptography_engineering/) (2010) by Ferguson, Schneier and Kohno.

### Is that all?
Nope. Ventura implements the improvements suggested in [How to Eat your Entropy and Have It Too](http://eprint.iacr.org/2014/167).

### So no tweaks at all?
Except for one. Entropy is no longer provided solely from the computer, but from remote sources as well. Random bytes from atmospheric, radiation and weather sources are retrieved from REST apis to seed the generator. 

However, this is entirely optional. Local computer sources only can still be used.

### Doesn't this slow down the PRNG?
Unfortunately it does, those requests take at least 100ms each. However, those are considered the ultimate sources of entropy.

### So?
Local entropy sources from the computer are still available. The generator can be started with either group or both. 
