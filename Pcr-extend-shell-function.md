```
pcr_extend() {
  ( echo -n "$1" | xxd -r -p
    echo -n "$2" | xxd -r -p
  ) | sha1sum | cut -d " " -f 1
}

PCRVALUE="0000000000000000000000000000000000000000"
PCRVALUE="$(pcr_extend "$PCRVALUE" "86454b08919afa1c912af74dc704b87bc08afe99")"
```