This page is currently a blog...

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

