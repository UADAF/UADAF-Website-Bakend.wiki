# Music API

## `/api/music`

Return structured JSON of music context.

#### Structure


```
Meta = {
  title: String
  format: String
  img: String
}

Type = MusicContext     -- root element in most cases
     | Group            -- group of authors
     | Author           -- contains tracks and albums
     | Album            -- contains tracks
     | getRootElement$* -- type of _root child of container.
                        -- contains only tracks

BaseObject = {
  type: Type                       -- type of object
  meta: Meta                       -- object's meta data
  children: String -> BaseObject   -- name of object to object
          | "_root" -> BaseObject  -- root object
          | [String]               -- tracks
}
```