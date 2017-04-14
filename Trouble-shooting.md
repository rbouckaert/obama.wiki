
# No ESS in Tracer at all!

When a parameter gets stuck at a value, the ESS cannot be calculate and Tracer reports and ESS of "-". This typically happens with indicator variables such as useExternalFreqs, hasInvariableSites and hasGammaRates, and is completely harmless.

The useExternalFreqs flags being stuck at 1 is not uncommon, as it means there is no support for the equal frequencies for all your partitions.

Likewise, hasInvariableSites being stuck at 1 means there is strong support for a proportion invariable sites, which happens when there are many invariable sites in an alignment.

And hasGammaRates being stuck at 1 means the data strongly supports gamma rate heterogeneity over not have rate heterogeneity.