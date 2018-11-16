* Zawieszanie się GUI, jeśli nie uda się połączyć do którejś z maszyn docelowych
* Ustalenie potrzeby zwracania informacji o tym, na jakiej maszynie odpalono które serwisy
* Musimy przestać wysyłać kropki, jeśli nie przychodzą metryki przez jakiś czas
* https://github.com/kanes115/MDM/issues/91
* w polu "machines" w opisie serwisu moglibyśmy nie wyświetlać id tylko nazwę maszyny może?
* https://github.com/kanes115/MDM/blob/master/mdm/lib/deployment/deploy_decider.ex#L13 niech to będzie konfigurowalne. (Potem w dokumentacji można się pochwalić pluginową architekturą)
* pretty print errors