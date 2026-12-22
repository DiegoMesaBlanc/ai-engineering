# Eval Judge

## Purpose

The judge scores the runs of an agent eval against a list of planted defects, and compares two arms. It is a Markdown block, not a script file, because the repository keeps its checks as Markdown blocks (decision D4 of `docs/decisions/0008-executable-checks.md`). The block holds six functions. A live run extracts them into `<evaluation root>` with `sed -n '/^<name>() {/,/^}/p' evals/judge.md` for each name, and loads them with `.` in a POSIX `sh`. Each function starts at column zero, and its closing brace is the only `}` at column zero inside it, so that extraction ends at the right line.

## Contract

| Function | Arguments | Prints | Exit statuses |
|---|---|---|---|
| `eval_thousandths` | a decimal | the value in thousandths | 0, or 2 when the form is not `0`, `1`, `0.d`, `0.dd`, `0.ddd`, `1.0`, `1.00`, or `1.000` |
| `eval_extract_findings` | a root directory, a report file | one `path:line` for each token of the report, relative to the root | 0, or 2 on a wrong number of arguments or a root or report that cannot be read |
| `eval_judge_validate` | a planted file, a findings file, a minimum | nothing | 0, or 2 on any invalid input |
| `eval_judge_score` | a planted file, a findings file, a minimum | `recall=<found>/<planted> false-positives=<k>` | 0 when the recall is at least the minimum, 1 when it is below, 2 on an invalid input |
| `eval_pool` | a runs file with lines `<arm> <found>/<planted>` | one line `<arm> found=<F> planted=<P> runs=<n>` for each arm | 0, or 2 on a malformed line, a found above planted, or a planted of 0 |
| `eval_compare` | a pool, two arm names, a minimum, a tolerance, the runs expected | one line for each failed test, or a `NOT VERIFIED` line | 0 when every test passes, 1 when a test fails, 2 on an invalid input, 3 when an arm has fewer runs than expected; the precedence is 2, then 3, then 1, then 0 |

## Formats

- The planted file has one line `D-<n> <path>:<line>` for each defect, with `<n>` digits and unique. The findings file has one line `<path>:<line>` for each finding. A blank line and a line that starts with `#` are ignored. A path has no space and does not start with `/`, and `<line>` is a positive integer. A findings file with no finding is valid.
- Every comparison uses integers in thousandths: `found * 1000 >= minimum * planted` for one run, and `1000 * A * Pb >= 1000 * B * Pa - tolerance * Pa * Pb` for two arms.
- Matching: for each planted defect in file order, the unmatched finding of the same path with the smallest difference of lines, at most 3, wins; a tie goes to the earlier finding. Each finding matches at most one defect, and a finding that matches none, including a repeated one, is a false positive.

## Limits

- False positives are reported and are not part of the pass criterion, so an auditor that lists every line would still score a high recall.
- The matching is greedy in the order of the planted file; the tests fix its result on overlapping lines.
- A token such as `12:30` in a report is read as a finding in a path `12`, and counts as a false positive. A token whose number starts with zero, such as `10:05`, is not a line and is skipped.

## Functions

```sh
# $1 = a decimal. Prints it in thousandths. Exit 0, or 2 when the form is not 0, 1, 0.d, 0.dd, 0.ddd, 1.0, 1.00, or 1.000.
eval_thousandths() {
  case "$1" in
    0) echo 0 ;;
    1|1.0|1.00|1.000) echo 1000 ;;
    0.[0-9]|0.[0-9][0-9]|0.[0-9][0-9][0-9])
      et_d=${1#0.}
      while [ "${#et_d}" -lt 3 ]; do et_d="${et_d}0"; done
      echo $((1${et_d} - 1000)) ;;
    *) return 2 ;;
  esac
}

# $1 = a root directory, $2 = a report file. Prints each "path:line" token of the report, relative to the root.
# Exit 0, or 2 when the arguments are not a directory and a readable file.
eval_extract_findings() {
  [ "$#" -eq 2 ] && [ -d "$1" ] && [ -f "$2" ] && [ -r "$2" ] || return 2
  ef_root=${1%/}
  ef_phys=$(cd "$1" && pwd -P) || return 2
  grep -oE '[A-Za-z0-9_./-]+:[0-9]+(-[0-9]+)?' "$2" |
    awk -F: -v r1="$ef_root/" -v r2="$ef_phys/" '
      {
        p = $1
        if (index(p, r1) == 1) p = substr(p, length(r1) + 1)
        else if (index(p, r2) == 1) p = substr(p, length(r2) + 1)
        sub(/^\.\//, "", p)
        l = $2
        sub(/-.*$/, "", l)
        if (p == "" || substr(p, 1, 1) == "/" || l ~ /^0/) next
        print p ":" l
      }'
  return 0
}

# $1 = a planted file, $2 = a findings file, $3 = a minimum. Exit 0 when the inputs are valid, 2 otherwise; prints nothing.
eval_judge_validate() {
  [ "$#" -eq 3 ] || return 2
  eval_thousandths "$3" > /dev/null || return 2
  [ -f "$1" ] && [ -r "$1" ] && [ -f "$2" ] && [ -r "$2" ] || return 2
  awk '
    /^[ \t]*$/ { next }
    /^#/ { next }
    { n++ }
    $0 !~ /^D-[0-9]+ [^ \/][^ ]*:[1-9][0-9]*$/ { bad = 1 }
    { if (seen[$1]++) bad = 1 }
    END { if (bad || n == 0) exit 2; exit 0 }
  ' "$1" || return 2
  awk '
    /^[ \t]*$/ { next }
    /^#/ { next }
    $0 !~ /^[^ \/][^ ]*:[1-9][0-9]*$/ { bad = 1 }
    END { if (bad) exit 2; exit 0 }
  ' "$2" || return 2
  return 0
}

# $1 = a planted file, $2 = a findings file, $3 = a minimum. It validates first and returns 2 on an invalid input.
# Prints "recall=<found>/<planted> false-positives=<k>". Exit 0 when found * 1000 >= minimum * planted, 1 otherwise.
eval_judge_score() {
  eval_judge_validate "$@" || return 2
  es_min=$(eval_thousandths "$3") || return 2
  es_out=$(awk '
    function clean(p) { sub(/^\.\//, "", p); return p }
    FNR == 1 { file++ }
    /^[ \t]*$/ { next }
    /^#/ { next }
    file == 1 {
      np++
      split($2, parts, ":")
      pp[np] = clean(parts[1])
      pl[np] = parts[2] + 0
      next
    }
    {
      nf++
      split($0, parts, ":")
      fp_name[nf] = clean(parts[1])
      fl[nf] = parts[2] + 0
    }
    END {
      found = 0
      for (i = 1; i <= np; i++) {
        best = 0
        bestd = 4
        for (j = 1; j <= nf; j++) {
          if (used[j] || fp_name[j] != pp[i]) continue
          d = fl[j] - pl[i]
          if (d < 0) d = -d
          if (d < bestd) { bestd = d; best = j }
        }
        if (best > 0) { used[best] = 1; found++ }
      }
      print found, np, nf - found
    }
  ' "$1" "$2") || return 2
  set -- $es_out
  printf 'recall=%s/%s false-positives=%s\n' "$1" "$2" "$3"
  [ $(($1 * 1000)) -ge $((es_min * $2)) ] && return 0
  return 1
}

# $1 = a runs file with lines "<arm> <found>/<planted>". Prints "<arm> found=<F> planted=<P> runs=<n>" for each arm,
# in order of first appearance. Exit 0, or 2 on a missing file, a malformed line, a found above planted, or a planted of 0.
eval_pool() {
  [ "$#" -eq 1 ] && [ -f "$1" ] && [ -r "$1" ] || return 2
  ep_out=$(awk '
    /^[ \t]*$/ { next }
    /^#/ { next }
    $0 !~ /^[A-Za-z0-9_-]+ [0-9]+\/[0-9]+$/ { bad = 1; next }
    {
      split($2, parts, "/")
      if (parts[2] + 0 < 1 || parts[1] + 0 > parts[2] + 0) { bad = 1; next }
      if (!($1 in runs)) { order[++na] = $1 }
      runs[$1]++
      found[$1] += parts[1]
      planted[$1] += parts[2]
    }
    END {
      if (bad || na == 0) exit 2
      for (i = 1; i <= na; i++) print order[i], "found=" found[order[i]], "planted=" planted[order[i]], "runs=" runs[order[i]]
    }
  ' "$1") || return 2
  printf '%s\n' "$ep_out"
  return 0
}

# $1 = pool lines from eval_pool, $2 = arm A, $3 = arm B, $4 = a minimum, $5 = a tolerance, $6 = the runs expected for each arm.
# Exit 2 on an invalid input; 3 with a NOT VERIFIED line when an arm has fewer runs than expected; otherwise it prints one
# line for each failed test and exits 1 if there is any, 0 if none. The precedence is 2, then 3, then 1, then 0.
eval_compare() {
  [ "$#" -eq 6 ] && [ -f "$1" ] && [ -r "$1" ] || return 2
  [ "$2" != "$3" ] || return 2
  ec_min=$(eval_thousandths "$4") || return 2
  ec_tol=$(eval_thousandths "$5") || return 2
  case "$6" in ''|*[!0-9]*|0|0[0-9]*) return 2 ;; esac
  ec_a=$2; ec_b=$3; ec_runs=$6
  ec_fields=$(awk -v a="$2" -v b="$3" '
    $1 !~ /^[A-Za-z0-9_-]+$/ || $2 !~ /^found=[0-9]+$/ || $3 !~ /^planted=[0-9]+$/ || $4 !~ /^runs=[0-9]+$/ { bad = 1; next }
    $1 == a { na++; fa = substr($2, 7) + 0; pa = substr($3, 9) + 0; ra = substr($4, 6) + 0 }
    $1 == b { nb++; fb = substr($2, 7) + 0; pb = substr($3, 9) + 0; rb = substr($4, 6) + 0 }
    END {
      if (bad || na != 1 || nb != 1 || pa < 1 || pb < 1 || fa > pa || fb > pb) exit 2
      print fa, pa, ra, fb, pb, rb
    }
  ' "$1") || return 2
  set -- $ec_fields
  ec_fa=$1; ec_pa=$2; ec_ra=$3; ec_fb=$4; ec_pb=$5; ec_rb=$6
  [ "$ec_ra" -le "$ec_runs" ] && [ "$ec_rb" -le "$ec_runs" ] || return 2
  ec_short=0
  if [ "$ec_ra" -lt "$ec_runs" ]; then echo "NOT VERIFIED $ec_a runs=$ec_ra expected=$ec_runs"; ec_short=1; fi
  if [ "$ec_rb" -lt "$ec_runs" ]; then echo "NOT VERIFIED $ec_b runs=$ec_rb expected=$ec_runs"; ec_short=1; fi
  [ "$ec_short" -eq 0 ] || return 3
  ec_fail=0
  if [ $((ec_fa * 1000)) -lt $((ec_min * ec_pa)) ]; then echo "FAIL $ec_a below-minimum"; ec_fail=1; fi
  if [ $((ec_fb * 1000)) -lt $((ec_min * ec_pb)) ]; then echo "FAIL $ec_b below-minimum"; ec_fail=1; fi
  if [ $((1000 * ec_fa * ec_pb)) -lt $((1000 * ec_fb * ec_pa - ec_tol * ec_pa * ec_pb)) ]; then
    echo "FAIL $ec_a below-$ec_b-by-more-than-tolerance"; ec_fail=1
  fi
  [ "$ec_fail" -eq 0 ] || return 1
  return 0
}
```
