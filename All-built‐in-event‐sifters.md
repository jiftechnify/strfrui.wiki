## Built-in sifters under `sifters` package

### Match event against Nostr filters
- `MatchesFilters(filters, mode)`

### Match event author (`pubkey`)
- `AuthorMatcher(matcher, mode)`
- `AuthorList(authors, mode)`

### Match event `kind`
- `KindMatcherFallible(matcher, mode)`
- `KindMatcher(matcher, mode)`
- `KindList(kinds, mode)`

### Match event `tags`
- `TagsMatcher(matcher, mode)`

### Limit event timestamp (`created_at`)
- `CreatedAtRange(timeRange, mode)`

### Match `content`
- `ContentMatcher(matcher, mode)`
- `ContentHasAnyWord(words, mode)`
- `ContentHasAllWords(words, mode)`
- `ContentMatchesAnyRegexp(regexps, mode)`
- `ContentMatchesAllRegexps(regexps, mode)`

### Set PoW minimum difficulty
- `PoWMinDifficulty(minDifficulty)`

### Match IP address of event source
- `SourceIPMatcher(matcher, mode, modeForUnknownSource)`
- `SourceIPPrefixList(ipPrefixes, mode, modeForUnknownSource)`


## Rate limiting sifters under `ratelimit` package

- `ByUser(quota, userKey)`
- `ByUserAndKind(quotas, userKey)`
