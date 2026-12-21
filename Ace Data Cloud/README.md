# Ace Data Cloud Seedance task lookup

This Requestly collection retrieves an existing Seedance video job after a timeout or handoff. Open this repository as a local workspace, then select **Ace Data Cloud → Retrieve an existing Seedance task**.

1. Set `ACE_DATA_CLOUD_API_KEY` in local variables. The credential needs access to the task API and to the original job.
2. Set `SEEDANCE_TASK_ID` to the top-level task ID returned by the original submission.
3. Send the request. If the response has no finish time, check it again later with the same ID.
4. For a completed response, check `response.success` and the returned status. A successful task's asset URL is in `response.data.video_url` or `response.data.content.video_url`.

The request reads one existing job. Video generation is a separate metered operation. The checked-in variables leave credentials and task IDs blank.

[Seedance Tasks API](https://docs.acedata.cloud/en/guides/seedance/seedance_tasks)
