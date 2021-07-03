# emojigg.Client

The emojigg Client. 

### Parameters:
**session: Optional[aiohttp.ClientSession]**
  
    The session you want to use for http requests. If none is specified one will be created for you.

### Attributes:
**None right now.**
    
### Methods:
**|coro| get_pack_from**

        Get pack from an attribute of the Pack.
        
        Parameters
        ----------
        attr: str
            The attribute of the Pack you want to search for
        value: str
            The vlaue you want the attribute to be.
        packs: List[Pack]
            The optional list of packs to search through. If none is specified a request will be made to get all packs.
            
        Returns
        -------
        Optional[Pack]

**|coro| fetch_emojis**

        Retreives approx 5000 emojis from the website.
        
        Returns
        -------
        List[Emoji]
      
**|coro| fetch_packs**

        Retreives packs from the website.
        
        Returns
        -------
        List[Pack]

**|coro| fetch_statistics**

        Retreives statistics about this website.
        
        Returns
        -------
        dict

**|coro| fetch_categories**

        Retreives categories from the website. Fetches the current categories
        
        Returns
        -------
        dict