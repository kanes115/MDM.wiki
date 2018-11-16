* Zawieszanie się GUI, jeśli nie uda się połączyć do którejś z maszyn docelowych
* Ustalenie potrzeby zwracania informacji o tym, na jakiej maszynie odpalono które serwisy
* Musimy przestać wysyłać kropki, jeśli nie przychodzą metryki przez jakiś czas
* https://github.com/kanes115/MDM/issues/91
* w polu "machines" w opisie serwisu moglibyśmy nie wyświetlać id tylko nazwę maszyny może?
* [decider module](https://github.com/kanes115/MDM/blob/master/mdm/lib/deployment/deploy_decider.ex#L13), [machines' metric interval](https://github.com/kanes115/MDM/blob/master/mdm/lib/monitoring/collect_machine_metric.ex#L4), [service metrics interval](https://github.com/kanes115/MDM/blob/master/mdm/lib/monitoring/collect_machine_metric.ex#L4) - niech to będzie konfigurowalne. (Potem w dokumentacji można się pochwalić pluginową architekturą, konfigurowalnością)
* pretty print errors
* Uprzątnąć logowanie (głównie backend) - usunąć wszystkie IO.inspect, ustalić, co chcemy logować i upewnić się, że to (i tylko to) jest logowane
