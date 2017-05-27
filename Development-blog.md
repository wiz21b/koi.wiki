27/5/2017:
> Ooooops, our server was partly down and the Koï demo was not
> working anymore. this is now fixed. Sorry for any inconvenience.

26/5/2017:
> More progress on generic stuff. Fixing some of my Qt components.
> Qt is still quite  amazing, even though it's super old.
> The code is getting better but it's still not perfect.
> I'd love it to be more declarative. The problem is that
> the data definition language (SQLAlchemy) is not expressive
> enough to wire to the GUI language (Qt + some layer of a mine)
> Because of that, all attempts to have a fully generic solution
> have failed so far. But there must be a way... Because 50%
> of the code I write is super dumb. What I'm aiming, I guess,
> is "semantic code". That is, if my data says that "price" is
> a fixed point number with a "€" unit, then I don't see any
> added value in restating that at the GUI level. At the GUI
> level, I must say I want the price to be input and the framework
> must do it on its own. I feel this is what all the frameworks
> do, but somehow, I didn't find anything doing that between
> SQLAlchemy and PySide. Maybe the web world is more up to 
> speed.

24/5/2017 :
> More work on making stuff more generic in the form handling code.
> Form handling implies copying data from the view to the model.
> Interestingly, I can't see any tools to do that. The matter is
> simple though : copy a field named F from an object to another.
> However, in practice, you have not a single object but sometimes a 
> tree of objects, some times the name in the source object is not
> the same as the name in the destination object, sometimes the
> data type must be converted before being copied,...

23/5/2017 : 
> I'm still working on some quality management from our dear customer.
> This is an opportunity to make some generic form handling. I've looked at REST and others
> but my idea remains the same : we're writing business software, so we may not need
> the full flexibility of those famous frameworks. I prefer less verbosity and more
> productivity (while sacrificing some functionality). Let's see how I can figure this
> out. (be cool though, I'm not trying to reinvent React, I'm not that lone cow boy :-))

