# id all
Normally, the `id` statement returns the first match it finds. With `id all`, all matches are returned.

For example:

	CF v,f,s;
	L F = v(1,2,3,4);
	id all v(?a,?b) = f(?a)*s(?b);

	Print +s;
	.end

returns all possible ways to partition `v` into two:

	F =
	   + f*s(1,2,3,4)
	   + f(1)*s(2,3,4)
	   + f(1,2)*s(3,4)
	   + f(1,2,3)*s(4)
	   + f(1,2,3,4)*s
	  ;

`id all` is useful in many scenarios, among which finding graph automorphisms.

# id_
