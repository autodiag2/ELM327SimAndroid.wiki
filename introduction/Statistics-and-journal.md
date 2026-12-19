# Statistics and journal

Use **Stats** in the bottom navigation to inspect exchanges during a simulation. The summary shows exchanges, requests, responses and the request rate for the session. **Top requests** ranks the commands received. Tap **View all** for the full list.

<img src="https://raw.githubusercontent.com/wiki/autodiag2/ELM327SimAndroid/media/stats.png" width="280" alt="Exchange statistics and top requests">

## Exchange entropy and time range

Scroll to **Exchange entropy** to view the recent request pattern. Choose **All**, **ELM config (AT)** or **Vehicle commands** to filter the curve. The information button explains the metric. Entropy is relative to the maximum observed value and is averaged over short intervals. The curve also decreases when no requests arrive.

Use the handles below the chart to select a time range. The embedded **Exchange journal** shows entries in the selected range. As older history expires, the selection is kept within the available time range.

<img src="https://raw.githubusercontent.com/wiki/autodiag2/ELM327SimAndroid/media/stats-entropy.png" width="280" alt="Entropy chart, time-range handles and exchange journal">

The maximum retained chart history is configured under **Settings → Statistics → Maximum entropy chart history**. The chart and exchange timeline retain the most recent window.

## Journal

Tap **Open journal** in Stats or **Journal** in the bottom navigation to inspect communication. Received and sent entries are marked **RX** and **TX**. The display includes hexadecimal and readable text where available.

<img src="https://raw.githubusercontent.com/wiki/autodiag2/ELM327SimAndroid/media/journal.png" width="280" alt="Journal with received and sent diagnostic commands">

Log settings include timestamps, duplicate grouping and decoded signal values. Adjust them under **Settings → General Settings**.
