
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Traceability Matrix - TMS</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            line-height: 1.6;
            max-width: 1000px;
            margin: 30px auto;
            padding: 20px;
            color: #24292f;
        }

        h1, h2 {
            border-bottom: 1px solid #d8dee4;
            padding-bottom: 8px;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            margin: 20px 0;
        }

        th, td {
            border: 1px solid #d0d7de;
            padding: 12px;
            text-align: left;
        }

        th {
            background: #f6f8fa;
        }

        .status {
            color: #1a7f37;
            font-weight: bold;
        }
    </style>
</head>
<body>

    <h1>Traceability Matrix - TMS</h1>

    <h2>1. Mục đích</h2>
    <p>
        Theo dõi mối liên kết giữa NEED, FEAT, UC và SUPL
        trong dự án TMS.
    </p>

    <h2>2. Bảng truy vết yêu cầu</h2>

    <table>
        <thead>
            <tr>
                <th>NEED ID</th>
                <th>FEAT ID</th>
                <th>UC ID</th>
                <th>SUPL ID</th>
                <th>Status</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td>NEED-01 (#2)</td>
                <td>FEAT-01 (#1)</td>
                <td>UC-DK-01 (#11)</td>
                <td>SUPL-P-01 (#12)</td>
                <td class="status">Ready</td>
            </tr>
        </tbody>
    </table>

    <h2>3. Mô tả liên kết</h2>
    <ul>
        <li>
            <strong>NEED-01:</strong>
            Sinh viên cần đăng ký môn học trực tuyến thuận tiện.
        </li>
        <li>
            <strong>FEAT-01:</strong>
            Đăng ký môn học trực tuyến.
        </li>
        <li>
            <strong>UC-DK-01:</strong>
            Sinh viên đăng ký môn học.
        </li>
        <li>
            <strong>SUPL-P-01:</strong>
            Hiệu năng - phản hồi ≤ 2s với 5.000 CCU.
        </li>
    </ul>

    <h2>4. Kết luận</h2>
    <p>
        Các yêu cầu được liên kết nhằm hỗ trợ truy vết
        từ nhu cầu ban đầu đến tính năng, Use Case
        và yêu cầu phi chức năng liên quan.
    </p>

</body>
</html>
