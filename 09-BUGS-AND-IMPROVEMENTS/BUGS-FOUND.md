# Bugs Discovered During Engineering Audits

1. **BUG-01:** 45s Ollama timeout when sending all 40 JSON tool schemas.
2. **BUG-02:** General knowledge (`"data science kia ha"`) misrouted to tenant search.
3. **BUG-03:** Pending option click concatenated onto tenant name (`"shan bhai schedule"`).
4. **BUG-04:** Nonexistent tenant (`"Abdul Ahad"`) leaked prior tenant figures and business-wide counts.
5. **BUG-05:** Unhardened `.xlsx` upload buffer passed directly to `ExcelJS` (`unzipper` Zip-Slip exposure).
