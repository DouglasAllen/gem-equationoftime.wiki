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