Put your figures (PDF, PNG, or JPG) in this directory.

Example LaTeX:

    \begin{figure}[htbp]
      \centering
      \includegraphics[width=0.9\linewidth]{figures/my_plot.pdf}
      \caption{Descriptive caption.}
      \label{fig:my_plot}
    \end{figure}

Replace the existing \figureplaceholder{...} calls with \includegraphics{...}.
