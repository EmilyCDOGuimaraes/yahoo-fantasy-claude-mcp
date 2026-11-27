# RAID Log & Lessons Learned

- R-01 (Risk): Hardcoded NFL endpoints in open-source MCP repos. Mitigation: Selected `spilchen/yahoo_fantasy_mcp` for native NHL/MLB support.
- R-02 (Risk): 60-minute Yahoo OAuth token expiry. Mitigation: Verified automated `refresh_token` flow locally.
- I-01 (Issue): Yahoo gated self-serve Fantasy API v2 apps (`403 Forbidden`). Resolution: Submitted single-user access request to Yahoo Sports Developer Support while completing local architecture and UAT in parallel.
