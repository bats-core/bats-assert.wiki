## Migrating from [jasonkarns/bats-assert][] (ie, bats-assert v1.1.1 on npm)

### flunk

Replace with [`fail`][fail] (from [bats-support][]).

### assert

No change; compatible with: [`assert`][assert]. 🎉 

### refute

No change; compatible with: [`refute`][refute]. 🎉 

### assert_success

If invoked without args, no change; compatible with: [`assert_success`][assert_success]. 🎉 

If invoked with optional `$output` comparison argument, replace `assert_success "foo"` with: `assert_success; assert_output "foo"`.

(The old `assert_success` helper, if provided an optional argument, would assert `$status == 0` *and* that `$output` equaled the optional argument. The new helper *only* asserts on the status code. Asserting on output must be done separately with [`assert_output`][assert_output].)

### assert_failure

If invoked without args, no change; compatible with: [`assert_failure`][assert_failure]. 🎉 

If invoked with optional `$output` comparison argument, replace `assert_failure "foo"` with: `assert_failure; assert_output "foo"`.

(The old `assert_failure` helper, if provided an optional argument, would assert `$status != 0` *and* that `$output` equaled the optional argument. The new helper *only* asserts on the status code. Asserting on output must be done separately with [`assert_output`][assert_output].)

### assert_equal

No change; compatible with: [`assert_equal`][assert_equal]. 🎉 

### assert_contains

If used to assert against `$output`, replace `assert_contains "$output" foo` with [`assert_output --partial foo`][assert_output_partial].

If used to assert against an arbitrary value, there is no replacement. 😞 

### refute_contains

If used to assert against `$output`, replace `refute_contains "$output" foo` with [`refute_output --partial foo`][refute_output_partial].

If used to assert against an arbitrary value, there is no replacement. 😞 

### assert_starts_with

If used to assert against `$output`, replace `assert_starts_with "$output" "foo"` with [`assert_output --regexp '^foo'][assert_output_regexp].

If used to assert against an arbitrary value, there is no replacement. 😞 

### assert_output

No change; compatible with: [`assert_output`][assert_output]. 🎉 

### assert_output_contains

Replace with [`assert_output --partial foo`][assert_output_partial].

### refute_output_contains

Replace with [`refute_output --partial foo`][refute_output_partial].

### assert_line

If merely checking for line existence (no line number argument), no change; compatible with: [`assert_line`][assert_line]. 🎉 

If asserting against a particular line number with the optional line number argument, replace: `assert_line N foo` with [`assert_line --index N foo`][assert_line_index].

### refute_line

If merely checking for line existence (no line number argument), no change; compatible with: [`refute_line`][refute_line]. 🎉 

If asserting against a particular line number with the optional line number argument, replace: `refute_line N foo` with [`refute_line --index N foo`][refute_line_index].

[jasonkarns/bats-assert]: https://github.com/jasonkarns/bats-assert
[bats-support]: https://github.com/jasonkarns/bats-support
[fail]: https://github.com/jasonkarns/bats-support#fail
[assert]: https://github.com/jasonkarns/bats-assert-1#assert
[refute]: https://github.com/jasonkarns/bats-assert-1#refute
[assert_success]: https://github.com/jasonkarns/bats-assert-1#assert_success
[assert_failure]: https://github.com/jasonkarns/bats-assert-1#assert_failure
[assert_equal]: https://github.com/jasonkarns/bats-assert-1#assert_equal
[assert_output]: https://github.com/jasonkarns/bats-assert-1#assert_output
[assert_output_partial]: https://github.com/jasonkarns/bats-assert-1#partial-matching
[refute_output_partial]: https://github.com/jasonkarns/bats-assert-1#partial-matching-1
[assert_output_regexp]: https://github.com/jasonkarns/bats-assert-1#regular-expression-matching
[assert_line]: https://github.com/jasonkarns/bats-assert-1#assert_line
[assert_line_index]: https://github.com/jasonkarns/bats-assert-1#matching-a-specific-line
[refute_line]: https://github.com/jasonkarns/bats-assert-1#refute_line
[refute_line_index]: https://github.com/jasonkarns/bats-assert-1#matching-a-specific-line-1