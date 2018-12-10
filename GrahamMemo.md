```
def multiply_str(x, y)
  c = x.chars.map{|i| i.to_i * y}
  d = c.reverse
  e = []
  moveup = 0
  d.each do |i|
    e.push ((i + moveup) % 10)
    moveup = (i.to_i + moveup) / 10
  end
  if !moveup.zero?
    e.push moveup
  end
  e.reverse.join
end

def factorial(x, y)
  if y == 1
    x
  else
    #
  end
end

p 98081*9 # =>
p multiply_str("98081", 9)

```