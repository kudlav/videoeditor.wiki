Pro JavaScript existuje řada testovacích frameworků. Dva nejčasttěji používané jsou \textit{Jasmine}\footnote{Jasmine -- \url{jasmine.github.io}} a \textit{QUnit}\footnote{QUnit\url{http://qunitjs.com}}. Jasmin testy lze vizualozovat nástroji \textit{Testem} (CLI runner) a \textit{Protractor} (klikání v browseru). \textit{Protractor} <- \textit{Selenium}.

?? Mocha pro Node.js + Typescript ??

\subsection{Průběžná integrace (CI)}
CI (Continous integration) - build server nad všemi commity spouští testy a v případě chyb reportuje. Vhodné pro práci více vývojářů na projektu. Známými nástroji je \textit{Jenkins} a \textit{TeamCity}. Build server postupuje v následujících krocích:
\begin{enumerate}
\item kontrola na novější verzi zdrojového kódu, zvýší se číslo sestavení
\item sestaví aplikaci na serveru
\item spustí server-side unit testy
\item zabalí aplikaci pro vývoj
\item zabalenou aplikaci nainstaluje ve vývojovém prostředí
\item spustí server-side integrační testy
\item spustí JavaScriptové unit testy, integrační testy a akceptační testy
\item označí build jako splňující testy nebo jako nevyhovující v případě, že selže jeden z předchozích bodů
\item v případě, že build neprochází testy, upozorní vývojáře, který danou změnu provedl
\end{enumerate}

\subsection{Cíl testování}
\begin{itemize}
\item testování modelu
\item testování stavu aplikace
\item test vykreslování
\item testování DOM událostí
\item akceptační testy
\end{itemize}
\cite{Mastering_TypeScript}