```ruby
# https://github.com/tohka/celes
# http://en.wikipedia.org/wiki/International_Atomic_Time

require 'celes'
require 'date'

p Celes::utctai(Celes::cal2jd(2000, 12, 23)[0] + Celes::cal2jd(2000, 12, 23)[1], 0)
#=> [2451901.5, 0.00037037037037037035]

p Date.new(2000, 12, 23).ajd.to_f
#=> 2451901.5
```
The Celes method demonstrated shows two outputs. One is the AJD(Astronomical Julian Date) and the other is a Float of the number of leap seconds that have been added by the Atomic Time International. Let's just see what that is.
```ruby
p DateTime.jd(0.5 + 2451901.5 + 0.00037037037037037035)
#=> #<DateTime: 2000-12-23T00:00:31+00:00 ((2451902j,31s,999987364n),+0s,2299161j)>
```
Notice the seconds for this date? As of this date there have been 31 seconds added.
Take a look at the source code for the function at https://github.com/tohka/celes/blob/master/ext/celes/utctai.c They were pretty good about documenting the source code at the IAU SOFA team. 