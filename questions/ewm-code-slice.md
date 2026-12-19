The context contains windows of real ABAP source from SAP EWM 2025 (S/4HANA): the
outbound warehouse-request API (/SCWM/CL_API_WHR_OUTBOUND with its interface), the
goods-movement engine (/SCWM/CL_GOODS_MOVEMENT) and the outbound delivery-order manager
(/SCWM/CL_DLV_MANAGEMENT_PRD). Some windows are truncated - the file names say which page
they are. When something is not in the visible window, say "not visible in this window"
instead of guessing.

Answer both:

## Q1 - goods issue path
Trace the goods issue posting of an outbound delivery order from the public API entry point
to the posting: which method starts it (in the API class), which method of the
goods-movement engine it reaches, and which checks run before the posting is allowed.
Give the method names in order and cite the file where each appears.

## Q2 - what blocks a goods issue or its cancellation
Group the validations that can prevent a goods issue or a goods-issue cancellation by
purpose: document/status, handling units, kit, serial numbers, account assignment, batch,
stock/quant, posting date. For each group: the method that implements it, one sentence on
what it rejects, and the file where it is visible.

Finish with a short table: check group | method | file.
