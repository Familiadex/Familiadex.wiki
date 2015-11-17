Aplikacja w Elmie otrzymuje `Signal Model` na porcie `backendModel`.

Na podstawie `backendModel` oraz `currentUser` przedstawia `view`.

Z `view` "można wrzucać(address) akcje"(Action) do `Signal.Mailbox actions`.

Akcje postaci `BackendAction` sa wybierane i wyrzucane przez port `modelUpdateCmd` jako `BackendCmd`.
Na postawie `BackendCmd` serwer zmienia model gry i odsyła wszystkim użytkownikom. 

Podsumowując:
 * Frontend - Dumb model rendering + actions dispatch based on `backendModel`
 * Backend - `BackendCmd` authorization and model changes based upon these
