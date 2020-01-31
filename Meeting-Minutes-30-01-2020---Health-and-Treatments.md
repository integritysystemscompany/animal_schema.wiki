Please find below the meeting minutes, which are also documented in GitHub Wiki pages Meeting Minutes 30 January
1.	Though there were slightly fewer participants than in the earlier webinars, we still got a good participation and suggestions.
2.	Reviewed the open issues related to Weights and Condition Scores.
3.	Regarding use of VeNom code - preference seemed to be to support scheme and value based on icarIdentifierType. For instance { "scheme": "org.venom", "id": "123456" } or { "scheme": "org.icar", "id": "234567" }.
4.	Discussed how withholding can be handled for export scenario. Options listed in Issue #26 
5.	Other points discussed have been raised as issues. Some of the key ones are noted below –
1.	#32 – Inventory control is not covered. We are currently addressing the treatments from an animal perspective but there could be other non-animal events covering acquisition, stock take and disposal of medicines
2.	#33- A global database of medicine is not readily available in any country except by screen scraping. Perhaps MLA could encourage development of some standard APIs atleast for Australia
3.	#34- Have an Exposure event to record exposures to toxins and environmental substances
4.	#35- Two approaches were discussed to handle treatment methods - Use procedure field or have a separate field 'method'.
