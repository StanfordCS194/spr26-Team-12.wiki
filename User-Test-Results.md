---                                                                                        
  Demo 2 — User Test Results
  
  Link to the results: https://docs.google.com/document/d/12UiPezr3qlSXJ-kbeTTRmSNoSKEy1FecsAGk0BGLqUg/edit?usp=sharing  
                                                                                        
  Three user tests were conducted during Demo 2. Feedback spanned verdict accuracy, extension
   reliability, pipeline speed, and report UX.                                               
                                                                                             
  ---                                                                                        
  Tester 1 — Ji Qi                                                                         
                                                                                             
  Setup: Tested via web app and Chrome extension on a fitness YouTube video.                 
                                                                                             
  Accuracy results:                                                                          
  - 8 claims extracted from a fitness video                                                  
  - Agreed with 6 out of 8 verdicts (75%)                                                    
  - 7 out of 8 claims were conclusive (1 returned insufficient evidence)                   
  - Credibility scores were rated as accurate                                                
                                                                                             
  Feedback:
  - Prefers the Chrome extension over the web app for day-to-day use                         
  - Would be more likely to use the tool for political fact-checking than fitness content  
  - Some sources felt tangentially related to the claim rather than specifically addressing  
  it                                                                                         
  - Found a verdict edge case: the claim "obesity is entirely based on genetic factors and   
  unrelated to lifestyle choices" returned Mixed instead of Contradicted — suggests the      
  boundary between Mixed and Contradicted needs to be sharpened in the pipeline              
                                                                                           
  ---                                                                                        
  Testers 2 — Andrew Grant & Nick Donaldson                                                
                                                                                             
  Setup: Tested the Chrome extension from scratch (unpacked install).
                                                                                             
  Feedback:                                                                                
  - Extension failed the "Test connection" check on first open — likely Render cold start or 
  wrong default backend URL; needs a more graceful first-run experience                      
  - Clip-report latency (30–90+ seconds) felt sluggish with no progress indicator beyond
  generic copy; testers were impatient without an ETA                                        
  - TikTok and Shorts caption extraction is unreliable compared to YouTube — the product     
  feels uneven across platforms                                                         
  - "Open full app" navigates to the hosted site but drops the in-progress report state;     
  users noticed the loss of continuity                                                     
                                                                                             
  ---                                                       
  Tester 3 — Tayo                                                                            
                                                                                             
  Setup: Tested the web app report flow in depth.
                                                                                             
  Feedback:                                                 
  - Move the low-extraction-signal warning to the very top of the report, before any claim
  verdicts, so users understand the confidence level before reading verdicts                 
  - Make the warning more explicit — e.g. "Low confidence: not enough reliable source data 
  was extracted to fully verify these claims" — to prevent users from overtrusting weak      
  reports                                                                                    
  - Keep the report panel open when a user clicks into a source, video, or website — the
  review flow should preserve context for side-by-side comparison                            
  - Add a side-by-side claim review mode where the original source stays visible next to the 
  verdict                                                                                   
  - Show the exact sentence, quote, or video timestamp that triggered each claim check to    
  make verdicts easier to audit                                                          
  - Clearly label and support all input formats (websites, videos, PDFs/screenshots, podcast 
  transcripts) so users know what the tool can handle                                       
  - For video claims, add timestamped extraction so users can jump directly to the moment in 
  the video being checked                                   
                                                                                             
  ---                                                       
  Summary of Recurring Themes                                                                
                                                            
  ┌──────────────────────────────────────────────────────┬─────────────────────┐
  │                        Theme                         │      Raised by      │             
  ├──────────────────────────────────────────────────────┼─────────────────────┤
  │ Extension reliability on first open                  │ Andrew & Nick       │             
  ├──────────────────────────────────────────────────────┼─────────────────────┤
  │ Pipeline speed / no progress feedback                │ Andrew & Nick       │             
  ├──────────────────────────────────────────────────────┼─────────────────────┤
  │ Source relevance quality                             │ Ji Qi               │             
  ├──────────────────────────────────────────────────────┼─────────────────────┤             
  │ Verdict boundary definitions (Mixed vs Contradicted) │ Ji Qi               │
  ├──────────────────────────────────────────────────────┼─────────────────────┤             
  │ Report context lost when navigating away             │ Andrew & Nick, Tayo │
  ├──────────────────────────────────────────────────────┼─────────────────────┤             
  │ Low-confidence warnings need more prominence         │ Tayo                │
  ├──────────────────────────────────────────────────────┼─────────────────────┤             
  │ Timestamped claim extraction for video               │ Tayo                │
  └──────────────────────────────────────────────────────┴─────────────────────┘          
