
# BÀI TẬP 1

* Phân tích ngắn gọn bối cảnh và Lý do thiết kế prompt:
  - Tiện ích giỏ hàng tạm thời của khách hàng trên ứng dụng Speedy Cart đang thực hiện log (đọc/ghi) khi người dùng thêm/bớt số lượng sản phẩm và lưu trực tiếp vào Database 
  - Điều này dẫn đến lằm tăng độ trễ trang web 

- Lý do: Thiết kế prompt để yêu cầu AI đề xuất nhiều phương pháp để giải quyết, từ đó để tìm ra giải pháp lưu trữ tối ưu nhẩt.

### Nội dung prompt:
```
Bạn là 1 kiến trúc sư hệ thống, hãy đề xuất ít nhất 3 phương án công nghệ lưu trữ dữ liệu giỏ hàng tạm thời (ví dụ: SQL Database, In-memory Redis Cache, Client-side Session/Cookie) theo bối cảnh Giỏ hàng tạm thời (Shopping Cart) của khách hàng trên SpeedyCart có tần suất đọc/ghi cực kỳ lớn khi người dùng thêm, bớt hoặc thay đổi số lượng sản phẩm. Việc ghi trực tiếp vào cơ sở dữ liệu quan hệ (SQL Database) truyền thống đang làm nghẽn hệ thống và tăng độ trễ trang web.
Yêu cầu: lập một bảng so sánh chi tiết giữa các phương án dựa trên các tiêu chí: Tốc độ đọc/ghi, Tính đồng nhất dữ liệu, Khả năng chịu lỗi/mất mát dữ liệu, và Độ phức tạp triển khai.
```

### Theo bối cảnh và yêu cầu:
- Đề xuất 3 phương án lưu trữ phổ biến nhất là:
  - SQL Database truyền thống
  - In-memory Redis Cache
  - Client-side Session/Cookie
- Bảng so sánh chi tiết:
  Dưới đây là bảng dữ liệu đã được chuyển đổi sang định dạng Markdown để bạn dễ dàng lưu trữ và sử dụng:

| Tiêu chí | SQL Database | In-memory Redis Cache | Client-side Session/Cookie |
| --- | --- | --- | --- |
| **Tốc độ đọc/ghi** | Thấp nhất. Mỗi thao tác add/remove/update thường phải ghi xuống đĩa, dễ tạo độ trễ cao khi traffic lớn. | Rất cao. Lưu trong RAM nên thao tác đọc/ghi cực nhanh, phù hợp giỏ hàng có tần suất thay đổi liên tục. | Rất nhanh ở phía client, không cần round-trip server cho mọi thao tác nếu xử lý cục bộ. Nhưng mỗi lần đồng bộ lại server thì vẫn có chi phí mạng. |
| **Tính đồng nhất dữ liệu** | Rất cao. ACID, phù hợp khi cần dữ liệu chuẩn xác và đồng bộ mạnh. | Trung bình. Có thể nhất quán trong phiên ngắn, nhưng nếu cấu hình thiếu chặt chẽ hoặc cache bị mất thì dễ lệch dữ liệu. | Thấp. Dữ liệu nằm ở trình duyệt, dễ bị sửa, mất, hoặc không đồng bộ giữa nhiều thiết bị/trình duyệt. |
| **Khả năng chịu lỗi / mất mát dữ liệu** | Rất tốt nếu có replication/backup. Ít rủi ro mất dữ liệu, nhưng hệ thống có thể chậm khi tải cao. | Trung bình. Nếu không bật persistence/replication, mất Redis là mất cart tạm thời. Có thể cải thiện bằng AOF/RDB/cluster. | Thấp nhất. Xóa cookie, đổi trình duyệt, hết session, hoặc người dùng tắt máy là có thể mất giỏ hàng. |
| **Độ phức tạp triển khai** | Thấp đến trung bình. Dễ triển khai, quen thuộc, nhưng phải tối ưu mạnh khi tải lớn. | Trung bình đến cao. Cần thiết kế TTL, eviction policy, cơ chế đồng bộ, backup, cluster/HA. | Thấp. Dễ làm nhất, triển khai nhanh. Nhưng giới hạn nhiều về bảo mật, dung lượng, và độ tin cậy. |
| **Phù hợp với giỏ hàng tạm thời** | Phù hợp khi ưu tiên lưu vết lâu dài, nhưng không tối ưu cho thao tác cực nhiều. | Rất phù hợp nhất cho cart tạm thời, đặc biệt khi cần tốc độ cao. | Chỉ phù hợp cho tình huống đơn giản, giỏ hàng nhỏ, ít yêu cầu đồng bộ. |
| **Khả năng mở rộng** | Hạn chế hơn khi write-heavy. | Rất tốt, nhất là khi scale ngang bằng cluster/sharding. | Phụ thuộc trình duyệt người dùng, không phải cách mở rộng phía server. |


- Mục tiêu là giảm nghẽn SQL và tăng tốc độ phản hồi, thì lựa chọn tốt nhất cho giỏ hàng tạm thời là:
  - Redis Cache làm lớp lưu trữ chính cho cart đang hoạt động.
  - SQL Database chỉ dùng để lưu giỏ hàng đã chốt, lịch sử đơn hàng, hoặc đồng bộ định kỳ.
  - Cookie/Session phía client chỉ nên dùng cho trường hợp rất đơn giản hoặc làm lớp phụ trợ.



### Minh chứng chạy thực tế: 
```
package com.speedycart.config;

import com.fasterxml.jackson.annotation.JsonTypeInfo;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.databind.jsontype.impl.LaissezFaireSubTypeValidator;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import org.springframework.data.redis.connection.RedisConnectionFactory;
import org.springframework.data.redis.core.RedisTemplate;

import org.springframework.data.redis.serializer.StringRedisSerializer;
import org.springframework.data.redis.serializer.GenericJackson2JsonRedisSerializer;

@Configuration
public class RedisConfig {

    @Bean
    public RedisTemplate<String, Object> redisTemplate(
            RedisConnectionFactory connectionFactory) {

        RedisTemplate<String, Object> template = new RedisTemplate<>();

        template.setConnectionFactory(connectionFactory);

        ObjectMapper mapper = new ObjectMapper();

        mapper.activateDefaultTyping(
                LaissezFaireSubTypeValidator.instance,
                ObjectMapper.DefaultTyping.NON_FINAL,
                JsonTypeInfo.As.PROPERTY);

        GenericJackson2JsonRedisSerializer serializer =
                new GenericJackson2JsonRedisSerializer(mapper);

        // Key Serializer
        template.setKeySerializer(new StringRedisSerializer());

        // Value Serializer
        template.setValueSerializer(serializer);

        // Hash Key Serializer
        template.setHashKeySerializer(new StringRedisSerializer());

        // Hash Value Serializer
        template.setHashValueSerializer(serializer);

        template.afterPropertiesSet();

        return template;
    }
}
```

- Cấu hình DTO:
```
package com.speedycart.cart.model;

import lombok.Data;

@Data
public class CartItem {

    private Long productId;

    private String productName;

    private Integer quantity;

    private Double price;
}
```

- Service lưu giỏ hàng:
```
package com.speedycart.cart.service;

import lombok.RequiredArgsConstructor;

import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.stereotype.Service;

import java.time.Duration;
import java.util.List;

@Service
@RequiredArgsConstructor
public class CartRedisService {

    private final RedisTemplate<String, Object> redisTemplate;

    private static final String CART_PREFIX = "cart:";

    public void saveCart(Long userId,
                         List<CartItem> items) {

        String key = CART_PREFIX + userId;

        redisTemplate.opsForValue()
                     .set(key,
                          items,
                          Duration.ofDays(7));
    }

    @SuppressWarnings("unchecked")
    public List<CartItem> getCart(Long userId) {

        String key = CART_PREFIX + userId;

        return (List<CartItem>)
                redisTemplate.opsForValue()
                             .get(key);
    }

    public void clearCart(Long userId) {

        redisTemplate.delete(CART_PREFIX + userId);
    }
}
```

- DTO giỏ hàng:
```
package com.speedycart.cart.model;

import lombok.Data;

@Data
public class CartItem {

    private Long productId;

    private String productName;

    private Integer quantity;

    private Double price;
}
```

- Service lưu giỏ hàng:
```angular2html
package com.speedycart.cart.service;

import lombok.RequiredArgsConstructor;

import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.stereotype.Service;

import java.time.Duration;
import java.util.List;

@Service
@RequiredArgsConstructor
public class CartRedisService {

    private final RedisTemplate<String, Object> redisTemplate;

    private static final String CART_PREFIX = "cart:";

    public void saveCart(Long userId,
                         List<CartItem> items) {

        String key = CART_PREFIX + userId;

        redisTemplate.opsForValue()
                     .set(key,
                          items,
                          Duration.ofDays(7));
    }

    @SuppressWarnings("unchecked")
    public List<CartItem> getCart(Long userId) {

        String key = CART_PREFIX + userId;

        return (List<CartItem>)
                redisTemplate.opsForValue()
                             .get(key);
    }

    public void clearCart(Long userId) {

        redisTemplate.delete(CART_PREFIX + userId);
    }
}
```