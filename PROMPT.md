look at this jira issue: https://redhat.atlassian.net/browse/BIFROST-1189. I need to determine the technical feasability of
    converting package mode systems into image mode systems. Image mode is analogous to a bootc managed system. There is a README.md
  file in this repo with some info. Also there are related repos in /sandbox. My main concern is how to convert from a package mode
  system into an image mode system in a "live" scenario via a single button. Should we allow reverting back to the package mode system?
   This would mean keeping the package mode files on disk which would essentially duplicate disk usage. Also, how do we manage the
  state conversion between the two? What about complex partition schemes? This seems to get very nuanced. Is there a simple happy path
  use case we should start with? What about the inspectah project, is this a good starting point for the automated conversion?
