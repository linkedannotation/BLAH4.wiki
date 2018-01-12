To collect working REST call examples to get annotations from annotation services. The collection may be used for a quick reference to use the services, and also for a comparison purpose.

## To get annotation to a piece of text

### PubDictionaries
```
curl http://pubdictionaries.org/text_annotation.json \
-F text="I have a stomach ache." \
-F dictionary=UBERON-AE
```

### OGER
```
curl https://pub.cl.uzh.ch/projects/ontogene/oger/upload/txt/odin \
-d "BRCA1 is important in breast cancer." 
```

### Tagger
```
curl http://tagger.jensenlab.org/OpenAnnotation' \
-F document="BRCA1 is important in breast cancer."
```