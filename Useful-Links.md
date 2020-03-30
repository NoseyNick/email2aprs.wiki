# Useful links:

[APRS101](https://tapr.org/pdf/APRS101.pdf) describes all the relevant packet formats. Probably safest to ignore MIC-E and pay more attention to standard Position / Object / Item formats

[APRS1.1 addendum](http://www.aprs.org/aprs11.html) gives some short notes on APRS-IS

All relevant: [Connecting](http://aprs-is.net/Connecting.aspx) to APRS-IS, 
[q Construct](http://www.aprs-is.net/q.aspx) and [q Algorithm](http://www.aprs-is.net/qalgorithm.aspx) are to be used to describe how our packets got onto APRS-IS, but are we to use `qAR,IGATECALL` "gating from RF" or `qAO` (RX-only) or something else considering this isn't direct from RF as such?

[APRS-IS.net](http://www.aprs-is.net/) makes it clear we should "**NOT** inject non-amateur radio content falsely identifying it as amateur radio stations. Use APRS Objects instead. APRS Objects are specifically apropos for non-amateur radio information" as we had planned (EG a licensed ham responsible for reporting the position of a non-ham supply vehicle). It also suggests 1/min as an appropriate rate-limiting "Beacon rate [...] for mobile [...] 20 minutes for fixed stations"

[APRS Messaging](http://www.aprs.org/aprs-messaging.html) describes a number of $X-to-APRS and APRS-to-$X gateways including email-to-APRS but says "[...] SMTP Email to the end APRS User in the field via his radio is the one remaining un-fulfilled link in the Universal Ham Radio Text Messaging System". Apparently "The fundamental obstruction to this simple yet powerful capability is simply the need for security and filters to protect the RF links from overload, possible abuse, and inappropriate material and spam". Our system of "pre-verified ham responsible for generation / maintenance of **TOKEN**s" would appear to solve almost all of the above, or combined with rate-limits probably all of the above?

We're not quite an igate as such, but some of [Hessu's IGATE-HINTS](https://github.com/hessu/aprsc/blob/master/doc/IGATE-HINTS.md) might be relevant?